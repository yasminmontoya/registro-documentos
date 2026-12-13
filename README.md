# Registro de documentos: backend

Prueba técnica para InnClod: una aplicación en Laravel para registrar documentos clasificados por tipo y proceso. Tiene vistas web propias y una API REST que usa el frontend en Angular ([registro-documentos-frontend](https://github.com/yasminmontoya/registro-documentos-frontend)).

## Funcionalidades

- Inicio de sesión de usuarios.
- Crear, listar, editar y eliminar documentos.
- Cada documento pertenece a un **tipo** y a un **proceso**.
- API REST para documentos, tipos y procesos.
- Datos de ejemplo con *seeders* (usuarios, tipos, procesos y documentos).
- Forzado de HTTPS en producción.

## API

| Recurso | Rutas |
|---|---|
| Documentos | `GET/POST /api/documentos`, `GET/PUT/DELETE /api/documentos/{id}` |
| Tipos | `GET/POST /api/tipos`, `GET/PUT/DELETE /api/tipos/{id}` |
| Procesos | `GET/POST /api/procesos`, `GET/PUT/DELETE /api/procesos/{id}` |

## Tecnologías

PHP 8.1 · Laravel 9 · MySQL · Laravel UI · Sanctum · Bootstrap 5 · Vite · desplegado en Railway

## Cómo ejecutarlo

Requisitos: PHP 8.1, Composer, Node.js y MySQL.

```bash
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
```

Configura la base de datos en `.env` y luego:

```bash
php artisan migrate --seed
php artisan serve
```

Abre `http://localhost:8000/`.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
