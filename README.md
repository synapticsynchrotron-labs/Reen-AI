# Reen-AI: Bangla AI SaaS Platform

A comprehensive AI SaaS platform featuring Bangla Language Model with role-based access control for Admins, Vendors, and Clients.

## Features

- 🇧🇩 **Bangla Language Support**: Native Bangla LLM integration
- 👥 **Multi-Role Architecture**: Admin, Vendor, and Client portals
- 🔐 **Secure Authentication**: JWT-based authentication with role-based access control
- 💼 **Multi-Tenant Support**: Isolated vendor and client environments
- 📊 **Analytics & Reporting**: Usage tracking and performance metrics
- 🎨 **Responsive UI**: Modern, user-friendly interface
- ⚡ **RESTful API**: Comprehensive backend API

## Architecture

```
reen-ai/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── utils/
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── context/
│   │   └── styles/
│   └── package.json
└── docs/
```

## Tech Stack

- **Backend**: Node.js, Express.js
- **Frontend**: React, Axios
- **Database**: MongoDB
- **Authentication**: JWT
- **AI**: Bangla LLM Integration
- **Deployment**: Docker, AWS/GCP

## Getting Started

### Prerequisites
- Node.js 16+
- MongoDB
- npm or yarn

### Installation

1. Clone repository
```bash
git clone https://github.com/synapticsynchrotron-labs/Reen-AI.git
cd Reen-AI
```

2. Backend Setup
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

3. Frontend Setup
```bash
cd frontend
npm install
npm start
```

## Documentation

See `/docs` directory for detailed documentation on:
- API Endpoints
- Database Schema
- Authentication Flow
- Deployment Guide

## License

MIT License - see LICENSE file for details
