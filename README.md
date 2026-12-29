# ALMAYA Tourism Platform

A marketplace for tourism services and experiences in Morocco, built with React, Node.js, Express and MySQL for a small business. The application is currently offline.

## Features

Visitors can create an account (email verification is required), browse offers by category or destination, fill a cart and send the order on WhatsApp. The payment page is simulated.

Administrators can create, edit and delete categories, locations and offers. Their role is checked on the server.

Passwords are hashed with bcrypt, the session uses an httpOnly JWT cookie that expires after one hour, and the authentication routes are rate limited.

## Stack

| Part | Tools |
|---|---|
| Frontend | React 19, React Router 7, Bootstrap 5 |
| Backend | Node.js, Express 5, MySQL2, Nodemailer |
| Hosting used | Railway (API and database), Vercel (frontend) |

## Run it locally

```bash
# backend (http://localhost:3001)
cd backend
npm install
npm start

# frontend, in a second terminal (http://localhost:3000)
cd frontend
npm install
npm start
```

## More

- [DEPLOYMENT.md](./DEPLOYMENT.md): how to deploy it on Railway and Vercel
- [CONFIGURATION.md](./CONFIGURATION.md): environment variables and credentails
