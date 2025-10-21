# IT Issue Reporting App — React + Flask (Dockerized)

This repository now includes **Dockerized deployment** for both frontend (React + Vite) and backend (Flask + SQLite).

---

## 🧱 Project Structure

```
it-issue-app/
├─ backend/
│  ├─ app.py
│  ├─ models.py
│  ├─ requirements.txt
│  ├─ Dockerfile
│  └─ database.db (auto-generated)
├─ frontend/
│  ├─ package.json
│  ├─ vite.config.js
│  ├─ src/
│  ├─ Dockerfile
│  └─ build/ (auto-generated)
└─ docker-compose.yml
```

---

## 🐳 Docker Setup

### backend/Dockerfile
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV FLASK_APP=app.py
EXPOSE 5000
CMD ["python", "app.py"]
```

### frontend/Dockerfile
```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### docker-compose.yml
```yaml
version: '3.9'
services:
  backend:
    build: ./backend
    container_name: it-issue-backend
    ports:
      - "5000:5000"
    volumes:
      - ./backend:/app
    environment:
      - FLASK_ENV=production
    restart: always

  frontend:
    build: ./frontend
    container_name: it-issue-frontend
    ports:
      - "3000:80"
    depends_on:
      - backend
    restart: always
```

---

## ⚙️ Environment Configuration

- Flask backend exposed on port **5000**
- React frontend served via Nginx on port **3000**
- Both containers start automatically via Docker Compose
- Backend and frontend communicate at `http://backend:5000` internally, but for local dev you can keep using `http://localhost:5000`

To make frontend work inside Docker, update **frontend/src/api.js**:
```javascript
const BASE = import.meta.env.VITE_API_BASE || 'http://localhost:5000/api';
```
And create `.env` file in **frontend/**:
```
VITE_API_BASE=http://backend:5000/api
```

---

## 🚀 How to Run with Docker

```bash
# From the root directory
cd it-issue-app

docker-compose build
docker-compose up -d
```

Then open:
- Frontend → http://localhost:3000
- Backend API → http://localhost:5000/api

Stop containers:
```bash
docker-compose down
```

---

## 🧩 Notes

- Data persistence: SQLite DB stored inside container (not mounted). You can persist with volume mapping:
```yaml
volumes:
  - ./backend/database.db:/app/database.db
```
- Modify JWT secret & admin credentials in `app.py` for production.
- You can host on any VPS or local Docker Desktop easily.

---

Would you like me to extend this to include **NGINX reverse proxy** for unified access (so frontend and backend both on same port, e.g. `http://localhost`)?
