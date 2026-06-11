<div align="center">

<img src="./assets/logo.jpg" alt="Logo" width="80" height="80">

# TradingSimulator 📈

A multiplayer stock trading simulator built with React, TypeScript, Express, and MongoDB.

Practice trading stocks, track portfolio performance, analyze market trends, and compete with other traders in a risk-free virtual environment.

</div>

---

## Features 

* 📈 Virtual stock trading
* 💼 Portfolio management
* 📊 Interactive stock charts
* 🔍 Stock search and watchlists
* 📰 Financial news integration
* 🏆 Leaderboard system
* 🔐 JWT-based authentication
* 🌙 Dark mode support
* 📱 Responsive design

---

## Architecture 

TradingSimulator follows a client-server architecture built around three main components:

### Frontend

The frontend is developed using React and TypeScript and provides the user interface for:

* User authentication
* Portfolio tracking
* Watchlist management
* Stock analysis
* Trade execution
* Leaderboard viewing

### Backend

The backend is built with Node.js and Express and is responsible for:

* Authentication and authorization
* Trade processing
* Portfolio calculations
* API integrations
* Database communication

### Database

MongoDB is used for storing:

* User accounts
* Portfolio data
* Trade history
* Watchlists
* Leaderboard information

### System Architecture

![Architecture Diagram](./assets/architecture.png)

---

## Tech Stack 💻

### Frontend

* React
* TypeScript
* Chakra UI
* Axios
* Highcharts
* React Router

### Backend

* Node.js
* Express
* MongoDB
* Mongoose
* JWT Authentication

### External Services

* MongoDB Atlas
* Cloudflare Turnstile
* AlphaVantage API
* NewsFilter API

---

## Prerequisites

* Node.js (v14.18+)
* MongoDB
* Cloudflare Turnstile

### Optional

* AlphaVantage API Key
* NewsFilter API Key

---

## Installation 

### Clone the Repository

```bash
git clone https://github.com/yh01yb/TradingSimulator.git
cd TradingSimulator
```

### Install Dependencies

Frontend:

```bash
cd app
npm install
```

Backend:

```bash
cd ../server
npm install
```

### Environment Variables

Create a `.env` file inside the `server` directory.

```env
TRADINGSIMULATOR_MONGODB_USERNAME=<username>
TRADINGSIMULATOR_MONGODB_PASSWORD=<password>
TRADINGSIMULATOR_MONGODB_CLUSTER=<cluster>
TRADINGSIMULATOR_JWT_SECRET=<secret>
TRADINGSIMULATOR_TURNSTILE_SECRET=<api-key>

# Optional
TRADINGSIMULATOR_NEWSFILTER_API=<api-key>
TRADINGSIMULATOR_ALPHAVANTAGE_API=<api-key>
```



---

## Running the Application

### Frontend

```bash
cd app
npm run dev
```

Frontend:

```text
http://localhost:5173
```

### Backend

```bash
cd server
npm run dev
```

Backend:

```text
http://localhost:3010
```

API Documentation:

```text
http://localhost:3010/api/docs
```

---

## Project Structure

```text
simulator-main
├── app
│   ├── src
│   │   ├── components
│   │   ├── pages
│   │   ├── services
│   │   ├── App.tsx
│   │   └── main.tsx
│   └── package.json
│
├── server
│   ├── src
│   └── package.json
│
└── assets
```

---

## Author

**Adi**

GitHub: https://github.com/yh01yb

