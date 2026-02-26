# Library Tracking System

> A Dockerized Django REST API for lending books, with Celery-powered email notifications.

![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-3.14-A30000?logo=django&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-5.3-37814A?logo=celery&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-6-DC382D?logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

## Overview

Library Tracking System is a backend for managing a library's catalogue and lending activity. It exposes REST endpoints for authors, books, members and loans, and adds purpose-built actions for loaning and returning books.

Work that doesn't belong in the request cycle, such as sending emails, is handed to Celery workers through Redis. State lives in PostgreSQL, and the whole stack (web app, database, broker and worker) starts with Docker Compose.

## Features

- **Complete CRUD API:** DRF `ModelViewSet`s for authors, books, members and loans. Read serializers nest related objects, and write operations accept `*_id` fields.
- **Lending workflow:** `POST /api/books/{id}/loan/` checks that a copy is available and that the member exists. It then creates the loan, decrements the available copies and queues a notification.
- **Returns:** `POST /api/books/{id}/return_book/` finds the member's active loan, marks it returned with a return date and restores the copy count.
- **Async notifications:** A Celery shared task emails the member when a book is loaned. It is dispatched with `.delay()` from the loan view.
- **Overdue reminders (partial):** A Celery task finds unreturned loans past their due date and emails the members. No periodic schedule is configured yet, so it has to be triggered manually.
- **Due-date handling (partial):** Loans have a default due date helper, and a `POST /api/loans/{id}/extend_due_date/` action is included. Both are still being finished (see Roadmap).
- **API ergonomics:** Global pagination with a page size of 10, and CORS support through `django-cors-headers`.
- **Admin:** All models are registered in the Django admin site.
- **Containerized environment:** Docker Compose runs PostgreSQL, Redis, the Django app (which migrates on start) and a Celery worker from a shared `.env` file.

## Architecture

The project is a single Django application (`library`) inside the `library_system` project, following a monolith-plus-worker design. DRF viewsets handle the HTTP API and PostgreSQL stores the data. Celery workers pull tasks from Redis for asynchronous work.

```mermaid
flowchart LR
    subgraph sg1["Client"]
        n_client["API client / Browser"]
    end
    subgraph sg2["Backend"]
        n_web["Django + DRF web app"]
        n_celery["Celery worker"]
    end
    subgraph sg3["Data"]
        n_db[("PostgreSQL")]
        n_redis[/"Redis broker"/]
    end
    subgraph sg5["External services"]
        n_email{{"Email backend (console)"}}
    end
    n_client -->|REST requests /api/...| n_web
    n_web -->|ORM reads and writes| n_db
    n_web -->|Enqueue send_loan_notification| n_redis
    n_redis -->|Deliver tasks| n_celery
    n_celery -->|Load loan and member data| n_db
    n_celery -->|Send emails| n_email
```

**How it works**

1. A client sends a REST request to `/api/...`.
2. The DRF viewset validates the request and reads or writes PostgreSQL through the ORM.
3. For a loan, the view creates the `Loan`, updates the book's stock and enqueues `send_loan_notification` on Redis.
4. The Celery worker picks up the task, loads the loan and member data, and sends the email. In development the email backend is the console, so messages appear in the worker logs.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python |
| Web framework | Django 4.2, Django REST Framework |
| Task queue | Celery 5.3 |
| Message broker | Redis |
| Database | PostgreSQL 13 (via psycopg2) |
| Libraries | django-cors-headers, python-dotenv |
| Infrastructure | Docker, Docker Compose |

## Project Structure

```
.
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── manage.py
├── .env.example
├── library_system/
│   ├── settings.py
│   ├── urls.py
│   ├── celery.py
│   └── pagination.py
└── library/
    ├── models.py
    ├── serializers.py
    ├── views.py
    ├── tasks.py
    ├── utills.py
    ├── admin.py
    └── migrations/
```

## Getting Started

### Prerequisites

- Docker
- Docker Compose

### Installation

```sh
git clone https://github.com/zain-mirza-1060/library-lending-api.git
cd library-lending-api
cp .env.example .env
docker-compose build
```

### Environment Variables

Fill in the values in `.env`.

| Variable | Description | Required |
|----------|-------------|----------|
| `SECRET_KEY` | Django secret key | Yes |
| `DEBUG` | Django debug flag (`1` or `0`) | No |
| `DJANGO_ALLOWED_HOSTS` | Space-separated allowed hosts | No |
| `DATABASE_URL` | Postgres URL listed in `.env.example`; `settings.py` uses the `POSTGRES_*` and `DB_*` variables instead | No |
| `POSTGRES_DB` | Database name | No |
| `POSTGRES_USER` | Database user | No |
| `POSTGRES_PASSWORD` | Database password | No |
| `DB_HOST` | Database host (default `db`) | No |
| `DB_PORT` | Database port (default `5432`) | No |
| `CELERY_BROKER_URL` | Redis broker URL | No |
| `CELERY_RESULT_BACKEND` | Celery result backend URL | No |
| `DEFAULT_FROM_EMAIL` | Sender address for notification emails | No |

### Running locally

```sh
docker-compose up
docker-compose run web python manage.py createsuperuser
```

The API is served at http://localhost:8000/api/ and the admin at http://localhost:8000/admin/.

### Running tests

```sh
docker-compose run web python manage.py test
```

`library/tests.py` is currently essentially empty, so there is no meaningful test suite yet.

### Building

```sh
docker-compose build
```

## Usage

Create a member and a book, then loan the book:

```sh
curl -X POST http://localhost:8000/api/members/ \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1}'

curl -X POST http://localhost:8000/api/books/1/loan/ \
  -H "Content-Type: application/json" \
  -d '{"member_id": 1}'
```

Return it:

```sh
curl -X POST http://localhost:8000/api/books/1/return_book/ \
  -H "Content-Type: application/json" \
  -d '{"member_id": 1}'
```

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`, `POST` | `/api/authors/`, `/api/books/`, `/api/members/`, `/api/loans/` | List and create |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/<resource>/{id}/` | Retrieve, update, delete |
| `POST` | `/api/books/{id}/loan/` | Loan a book to a member |
| `POST` | `/api/books/{id}/return_book/` | Return a loaned book |
| `POST` | `/api/loans/{id}/extend_due_date/` | Extend a due date (in progress) |

## Roadmap

- [ ] Fix `Loan.save` so it computes a default due date and persists the loan
- [ ] Fix the `extend_due_date` action
- [ ] Schedule the overdue check with Celery beat
- [ ] Add automated tests

## License

Released under the MIT License, see [LICENSE](LICENSE).
