# 🐍 Python Backend Journey

Personal learning journal on the path to **Junior+ Python Backend Developer**.

Daily practice of Python, async programming, FastAPI, PostgreSQL, Redis, testing, and production deployment — one day at a time.

---

## 📊 Status

![Last Commit](https://img.shields.io/github/last-commit/zen-dix/python-roadmap)
![Repo Size](https://img.shields.io/github/repo-size/zen-dix/python-roadmap)
![Python](https://img.shields.io/badge/python-3.12-blue)

> Full 115-day roadmap → [docs/Days new.md](./docs/Days%20new.md)

---

## 🗺️ Roadmap Overview (12 Phases)

Instead of manually updating progress badges every session, here is the full curriculum structure covered across 115 days:

1. **Python Basics** — syntax, control flow, loops, built-in data structures
2. **Functions, Files & Errors** — scope, `pathlib`, JSON, exceptions, refactoring
3. **Tooling, Git & Decorators** — `venv`, branching, `*args`/`**kwargs`, closures, `itertools`
4. **OOP** — encapsulation, inheritance, polymorphism, magic methods, composition
5. **SQL & SQLite** — relational basics, CRUD queries, `JOIN`s, Python integration
6. **Asyncio** — event loop, tasks, `gather`, `TaskGroup`, `Semaphore`, `httpx.AsyncClient`
7. **Typing, HTTP & FastAPI Core** — `typing`, `uv`/`ruff`/`mypy`, Pydantic v2, DI, middleware, lifespan
8. **PostgreSQL & Async SQLAlchemy 2.0** — indexes, `EXPLAIN ANALYZE`, transactions, `asyncpg`, Alembic, Repository/UoW
9. **Auth, Security & Real-World APIs** — OWASP, `argon2`/`bcrypt`, JWT + refresh rotation, RBAC, S3/MinIO, WebSockets/SSE
10. **Redis, Caching & Queues** — Cache-Aside, rate limiting, idempotency, Taskiq/ARQ/Celery, brokers
11. **Testing, Code Quality & Profiling** — `pytest`, `pytest-asyncio`, DB rollbacks, mocking, `pre-commit`, SOLID
12. **Docker, CI/CD & Production** — multi-stage builds, Docker Compose, GitHub Actions, observability, Linux VPS + Nginx/Caddy

---

## 🎯 Goal & Tech Stack

Build a solid, production-oriented backend foundation ready for Junior+ roles and internships.

**Core Stack:**
- **Language & Tooling:** Python 3.12+, `uv`, `ruff`, `mypy`, `pre-commit`
- **Web & Async:** FastAPI, Pydantic v2, `asyncio`, `httpx`, WebSockets / SSE
- **Data & Caching:** PostgreSQL, Async SQLAlchemy 2.0, Alembic, SQLite, Redis
- **Security & Testing:** JWT (access/refresh), RBAC, `argon2`/`bcrypt`, `pytest`, `pytest-asyncio`
- **Infra & Ops:** Docker, Docker Compose, GitHub Actions, Linux VPS, Nginx / Caddy, Gunicorn / Uvicorn

---

## 📁 Structure

```text
days/
├── day_25/
│   ├── task1.py
│   ├── task2.py
│   └── ...
├── day_26/
└── ...
```

Each `day_XX/` folder contains self-contained engineering tasks and solutions for that day.  
*Note: Days 1–24 were completed locally before initializing this Git repository.*

---

## 📌 How I Study

I follow a structured 115-day plan (45–90 minutes per session) at my own pace, combining theory with realistic backend tasks.

I use a custom AI mentor with strict rules:
- Prepares each day's structure: theory, idiomatic examples, common pitfalls, and engineering tasks
- **Never** writes solutions for me
- Only points to problematic areas and asks guiding questions when I get stuck
- Every line of solution code in this repository is written by me

Full mentor prompt → [docs/Prompt new.md](./docs/Prompt%20new.md)

---

## 📄 License

MIT

