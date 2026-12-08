FROM node:14

WORKDIR /usr/src/app

# Dependencies first: this layer is cached while package*.json does not change
COPY package*.json ./
RUN npm install

# Code and .env
COPY . .

EXPOSE 5000

# package.json "start" runs "nodemon index.js": nodemon is not installed and index.js does not exist
CMD ["node", "app.js"]
