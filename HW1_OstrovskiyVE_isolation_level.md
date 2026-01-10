# Virtual Machines (Cloud.ru) https://console.cloud.ru/spa/svp?projectId=69999999-62f8-4c02-9c3e-b86201640e37&customerId=6626ca95-f545-4420-85a9-2bd055fdbee3

# 1. Создание проекта. 

Создана виртуальная машина:

name vm: vm-e0ed3d Free Tier Vm

Создать сеть:
Каталог: default
Имя: ru.AZ-2 / 479a4ab3-3ff3-4972-95c5-7610bac5c0bb

Доступ
username: user1
usermame: user2

# 2. Настройка SSH-доступа.
Для генерации ключа ssh я буду использовать устаолвеный Git-CMD

Сгенерировать ssh-key:
```bash
ssh-keygen -t rsa -b 2048
name ssh-key: id_ed25519
```
Далее в процессе генарции вводим пароль для файла ключей. После этого я создал ВМ-ку в cloud.ru c именем **vm-e0ed3d** и сохранил в ее настройки содержимое файла 
id_ed25519.pub.

Подключение к VM выполлнить не могу так как с моего корпоратиыного ноутбука нет доступа к IP в claud.ru. Хотя я создал в ВМ-ке подсеть с публичным IP 82.202.141.15.
Поэтому я воспользуюсь встроенной консолью Cloud.ru и подключусь к созданоой ВМ-ке через сайт:
https://console.cloud.ru/spa/svp/virtual-machines/0016f7e3-3706-455f-b318-9a808ae9de74/view/vnc


# 3. Установка PostgreSQL.

Установка Postgres:
sudo apt update && sudo apt upgrade -y && sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list' && wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add - && sudo apt-get update && sudo apt-get -y install postgresql && sudo apt install unzip && sudo apt -y install mc

pg_lsclusters

sudo -u postgres psql

-----
Установить пароль для Postgres:
\password   #postgres
\q

Добавить сетевые правила для подключения к Postgres:
sudo nano /etc/postgresql/17/main/postgresql.conf
#listen_addresses = 'localhost'
listen_addresses = '*'

sudo nano /etc/postgresql/17/main/pg_hba.conf
#host    all             all             127.0.0.1/32            scram-sha-256 password
host    all             all             0.0.0.0/0               scram-sha-256 

sudo pg_ctlcluster 17 main restart

```
user1@vm-e0ed3d:~$ sudo pg_ctlcluster 17 main restart
user1@vm-e0ed3d:~$ 
user1@vm-e0ed3d:~$ pg_lsclusters
Ver Cluster         Port Status Owner    Data directory                         Log file
17  main            5432 online postgres /mnt/data/var/lib/postgresql/17/main   /var/log/postgresql/postgresql-17-main.log
```

# 4. Подключение к PostgreSQL.

Подключение к Postgres:
psql -h 82.202.141.15 -p 5432 -U postgres
--------

\l

##  Создадим БД для тестов. Переключаемся в нее из первой сессии под user1. Отключаем Autocommit.

```
postgres=# create database otus;
CREATE DATABASE
postgres=#
```

Переключаемся в нее из первой сессии под user1 и отключаем autocommit.

```
\c otus
\set AUTOCOMMIT off
```

##  Подключаемся к БД otus из второй сессии под user2. Отключаем Autocommit.

```
psql -h 82.202.141.15 -p 5432 -U postgres
\c otus
\set AUTOCOMMIT off
```

# 5. Работа с транзакциями.

##    tty1 console user1

```
create table shipments(id serial, product_name text, quantity int, destination text);
insert into shipments(product_name, quantity, destination) values('bananas', 1000, 'Europe');
insert into shipments(product_name, quantity, destination) values('coffee', 500, 'USA');
commit;
```

# 6. Изучение уровней изоляции.

Проверьте текущий уровень изоляции с помощью команды:

```
show transaction isolation level;
```
Результпт:
```
**transaction_isolation** 
-----------------------
 read committed
(1 row)
```


##    TRANSACTION ISOLATION LEVEL READ COMMITTED;
###    tty1 console user1

```
begin;
insert into shipments(product_name, quantity, destination) values('sugar', 300, 'Asia');
```

###    tty2 console user2

```
begin;
select \* from shipments;
```

В выборку в этой сессии попали только те данные, которые были вставлены сразу же после создания таблицы потому, что на этом уровне изоляции (кстати - по умолчанию)
READ COMMITTED **не допускается чтение незафиксированных данных**.

Зафкиксируем транзакцию COMMIT в сессии tty1 console user1 и после этого в сессии tty2 console user2 новая запись попадет в выборку.

# 7. Эксперименты с уровнем изоляции Repeatable Read.

## TRANSACTION ISOLATION LEVEL REPEATABLE READ;
###  tty1 console user1

```
begin;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SHOW TRANSACTION ISOLATION LEVEL;
```

Результат:
```
**transaction_isolation** 
-----------------------
 repeatable read
(1 row)
```

insert into shipments(product_name, quantity, destination) values('bananas', 2000, 'Africa');

###  tty2 console user2
```
begin;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
select \* from shipments;
```
В выборку не попала новая запись так как уровень изоляции REPEATABLE READ не допускает феномен неповторяющегося чтения данных, кроме того в PostgreSQL 
на этом уровне не допускается и чтение фантомных строк.

Завершите первую транзакцию с помощью commit; и снова выполните select \* from shipments во второй сессии. Видите ли вы новую запись теперь?
### tty1 console user1
```
COMMIT;
```

### tty2 console user2
В выборку во второй сессии все еще не попала новая запись потому, что на уровне изоляци Repeatable Read приложение должно быть готово 
(в данном случае вторая сессия), что потребуется еще раз выполнить транзакцию, так как транзакция tty2 console user2 создала снимок данных однократно
только перед выполнением SQL запроса select.
Завершите вторую транзакцию и снова выполните select \* from shipments. Видите ли вы новую запись? 
Вот теперь ее видно по той причине, которая была озвучена выше:

***так как транзакция tty2 console user2 создала снимок данных однократно
только перед выполнением SQL запроса select.***

