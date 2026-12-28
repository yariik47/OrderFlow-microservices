# OrderFlow — микросервисная платформа обработки заказов

Проект на микросервисной архитектуре. Включает регистрацию пользователей, каталог товаров, оформление и оплату заказов, аналитику и SPA-витрину.

## Архитектура

Взаимодействие с бэкендом идёт через API Gateway. Каждый сервис изолирован в отдельном Docker-контейнере.

### Сервисы

| Сервис | Назначение |
|---|---|
| `api-gateway` | Единая точка входа, маршрутизация и проверка JWT |
| `auth-service` | Регистрация, авторизация, выдача токенов |
| `catalog-service` | Каталог товаров |
| `order-service` | Создание и управление заказами |
| `payment-service` | Обработка платежей |
| `analytic-service` | Сбор и выдача аналитики |
| `frontend` | Клиентское приложение (React + TypeScript + Vite) |

### Инфраструктура

- `infra/docker-compose.core.yml` — основные сервисы (auth, catalog, order, payment, api-gateway)
- `infra/docker-compose.analytic.yml` — аналитический сервис
- `infra/nginx/` — конфигурация Nginx
- `infra/.env.*.example` — примеры переменных окружения

## Стек

- **Backend:** Python, Docker, JWT
- **Frontend:** React, TypeScript, Vite
- **Инфраструктура:** Docker Compose, Nginx

## Структура проекта

```text
microservices-orderflow/
├── analytic-service/
├── api-gateway/
├── auth-service/
├── catalog-service/
├── frontend/
├── infra/
│   ├── nginx/
│   ├── docker-compose.core.yml
│   ├── docker-compose.analytic.yml
│   ├── .env.core.example
│   └── .env.analytic.example
├── order-service/
└── payment-service/
```

## Запуск

### Бэкенд

```bash
docker compose -f infra/docker-compose.core.yml up -d --build
```

Опционально — аналитический сервис:

```bash
docker compose -f infra/docker-compose.analytic.yml up -d --build
```

Остановка:

```bash
docker compose -f infra/docker-compose.core.yml down
docker compose -f infra/docker-compose.analytic.yml down
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Production-сборка:

```bash
cd frontend
npm run build
```
