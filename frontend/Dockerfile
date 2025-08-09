# frontend/Dockerfile
# Première étape : build de l'application React
FROM node:20-alpine as builder
WORKDIR /app
# Copie les fichiers de dépendances (si vous utilisez npm)
COPY package.json package-lock.json ./ 
# Installe les dépendances
RUN npm install 

COPY . .
# Exécute la commande de build de l'application React
RUN npm run build 

# Deuxième étape : servir l'application avec Nginx
FROM nginx:alpine
# COPY nginx.conf /etc/nginx/conf.d/default.conf # Laissez commenté pour l'instant
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
