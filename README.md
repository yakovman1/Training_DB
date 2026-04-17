# Учебный проект: Apache Airflow + PostgreSQL

**Максимально простой и стабильный демонстрационный стек для публичного курса**

Из проекта полностью убраны **Redis** и **Superset**. Теперь используется только PostgreSQL + Airflow в режиме `SequentialExecutor`. Это делает проект очень лёгким для понимания и запуска студентами.

Идеально подходит для курсов по **DevOps**, **Data Engineering**, **MLOps**, **Backend** или **Python Development**.

---

## 🎯 Цели обучения

После работы с этим проектом студенты научатся:

- Использовать **init-контейнеры** (`airflow-init`)
- Правильно настраивать зависимости между сервисами (`depends_on` + `condition`)
- Работать с `healthcheck` и `service_completed_successfully`
- Организовывать volumes и исправлять права доступа (UID 50000 у Airflow)
- Использовать `env_file` и переменные окружения
- Запускать Airflow в режиме `SequentialExecutor` (без Redis)
- Понимать базовую архитектуру оркестратора задач

---

## 🛠 Технологический стек

- **PostgreSQL 16** — база данных для метаданных Airflow
- **Apache Airflow 2.8.1** — оркестрация пайплайнов (`SequentialExecutor`)
- **Docker Compose** (v2+)

---

## 🚀 Быстрый старт

### 1. Клонируйте репозиторий

```bash
git clone <ваш-репозиторий>
cd Training_DB
```

### 2. Настройте переменные окружения

```bash
cp .env.example .env
```

> **Важно:** В учебных целях используются простые пароли (`admin`/`admin`).  
> В реальном проекте **обязательно** замените их на сильные.

### 3. Запустите проект

```bash
# Первый запуск (инициализация базы и создание админа)
docker compose up -d

# Следим за инициализацией
docker compose logs -f airflow-init
```

### 4. Проверьте работу

```bash
docker compose ps
```

---

## 📍 Доступ к сервисам


| Сервис         | Адрес                                          | Логин / Пароль    | Примечание                |
| -------------- | ---------------------------------------------- | ----------------- | ------------------------- |
| **Airflow**    | [http://localhost:8080](http://localhost:8080) | `admin` / `admin` | Веб-интерфейс + Scheduler |
| **PostgreSQL** | `localhost:5432`                               | `admin` / `admin` | База `airflow` + `test`   |


---

## 📁 Структура проекта

```
.
├── docker-compose.yml          # Основная конфигурация (упрощённая)
├── .env                        # Переменные окружения (не коммитится)
├── .env.example                # Пример переменных
├── init.sql                    # Создание баз данных
├── README.md                   # Этот файл
└── airflow/
    ├── dags/                   # Сюда кладите свои DAG'и (примеры)
    ├── logs/
    └── plugins/
```

---

## 🔧 Как это работает

### 1. `setup-folders`

Создаёт папки и исправляет права доступа (`chown -R 50000:50000`), чтобы Airflow мог писать логи.

### 2. `postgres`

Создаёт базы `airflow` и `test` через `init.sql`.

### 3. `airflow-init`

- Выполняется один раз
- Применяет миграции (`airflow db migrate`)
- Создаёт пользователя `admin`

### 4. `airflow-webserver` и `airflow-scheduler`

Запускаются после успешной инициализации.

Используется `SequentialExecutor` — самый простой режим, не требующий Redis или Celery.

---

## 📚 Что изучить дальше

1. Создать свой первый **DAG** в папке `airflow/dags/`
2. Перейти на `CeleryExecutor` (потребует Redis или RabbitMQ)
3. Добавить подключения к внешним системам (S3, базы данных, API)
4. Настроить `airflow.cfg` через volume
5. Добавить мониторинг и логирование
6. Развернуть в Kubernetes (Helm chart Airflow)

---

## Полезные команды

```bash
# Логи
docker compose logs -f airflow-webserver
docker compose logs -f airflow-init

# Перезапуск Airflow
docker compose restart airflow-webserver airflow-scheduler

# Полная очистка
docker compose down --volumes --remove-orphans

# Запуск
docker compose up -d
```

---

**Создано специально для публичного курса.**