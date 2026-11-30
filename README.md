# CODL-SUSL — Management & Analytics System

CODL-SUSL is a web application project for the Center for Open and Distance Learning at Sabaragamuwa University of Sri Lanka. It is intended to support operational management and analytics for the centre.

## Architecture
The repository contains two main applications:

- `frontend/` — React and TypeScript application built with Vite
- `backend/` — Laravel API application

## Tech stack
**Frontend**
- React
- TypeScript
- Vite
- React Router
- Axios
- Recharts
- Framer Motion
- jsPDF and html2canvas

**Backend**
- PHP 8.2+
- Laravel 12
- Laravel Sanctum
- Composer

## Requirements
- Node.js and npm
- PHP 8.2 or later
- Composer
- A database supported by the Laravel configuration

## Setup
### Backend
```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Configure the database and any required service credentials in `backend/.env`.

### Frontend
Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Configure the API base URL using the variable names referenced by the frontend source.

## Build and checks
Frontend:
```bash
npm run build
npm run lint
```

Backend:
```bash
php artisan test
```

## Security
Do not commit environment files, production database dumps, access tokens or private keys. Keep server-only credentials out of frontend configuration.

## Project status
This README describes the repository structure and declared dependencies. Verify the current modules, role permissions, analytics and deployment configuration against the latest implementation before relying on them in production.
