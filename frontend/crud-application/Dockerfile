FROM node:16 AS build
WORKDIR /app
COPY . .
RUN npm ci && npx ng build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/angular-mean-crud-tutorial /usr/share/nginx/html
