# Tarea Docker – Redes, Volúmenes y Docker Compose

## Objetivo
El objetivo de esta tarea es demostrar el uso correcto de Docker mediante la creación y configuración de redes, volúmenes, contenedores y la orquestación de servicios utilizando Dockerfile y Docker Compose, aplicando buenas prácticas de organización y persistencia de datos.

---

## Estructura del proyecto

tarea-docker
├── postgres
│ └── Dockerfile
├── nginx
│ ├── Dockerfile
│ └── html
│ └── index.html
├── compose-dockerfile
│ └── docker-compose.yml
├── compose-directo
│ └── docker-compose.yml
└── README.md


---

## Red y Volumen Docker

- **Red Docker:** `redtarea`
- **Volumen Docker:** `volumentarea`

Estos recursos permiten la comunicación entre contenedores y la persistencia de datos de la base de datos.

---

## Servicios

### Base de datos (PostgreSQL)
- Imagen base: `postgres:16`
- Persistencia de datos en: `/var/lib/postgresql/data`
- Contenedor conectado a la red `redtarea`
- Volumen utilizado: `volumentarea`

### Servicio web (Nginx)
- Imagen base: `nginx:alpine`
- Página web simple `index.html`
- Servicio publicado en el puerto **8080** del host
- Contenedor conectado a la red `redtarea`

---

## Docker Compose con Dockerfile

Ubicado en la carpeta `compose-dockerfile`, este archivo construye las imágenes a partir de los Dockerfile personalizados.

### Ejecución:

```bash
docker network create redtarea
docker volume create volumentarea
cd compose-dockerfile
docker compose up -d --build

```bash
cd ~/tarea-docker
nano README.md


## Docker Hub

- **Usuario Docker Hub:** xfoxterx

### Imágenes publicadas:
- xfoxterx/postgres_tarea:1.0
- xfoxterx/nginx_tarea:1.0