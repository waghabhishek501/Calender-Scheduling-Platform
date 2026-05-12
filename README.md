# 📅 Calendar Scheduling Platform

A full-stack calendar scheduling platform that allows users to create event types, manage availability, and let others book meetings — similar to Calendly.

---

## 🚀 Features

- 🔐 JWT-based authentication (Sign up / Sign in)
- 🗓️ Create and manage event types
- ⏰ Set weekly availability with time slots
- 📆 Public booking page for scheduling meetings
- 🔗 Google Calendar integration via OAuth
- 📋 View upcoming and past meetings
- 🌐 External booking flow with calendar picker

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| Node.js + Express | REST API server |
| TypeScript | Type safety |
| TypeORM | ORM for database |
| PostgreSQL | Database |
| Passport.js + JWT | Authentication & OAuth |
| Google APIs | Google Calendar integration |
| bcrypt | Password hashing |
| date-fns | Date utilities |

### Frontend
| Technology | Purpose |
|---|---|
| React 19 + TypeScript | UI framework |
| Vite | Build tool |
| Tailwind CSS | Styling |
| React Query (TanStack) | Server state management |
| Zustand | Client state management |
| React Hook Form + Zod | Form handling & validation |
| React Router v7 | Client-side routing |
| Radix UI | Accessible UI components |
| Axios | HTTP client |
| Sonner | Toast notifications |

---

## 📁 Project Structure

```
Calender-Scheduling-Platform/
├── backend/
│   └── src/
│       ├── config/          # App, DB, OAuth, Passport config
│       ├── controllers/     # Route controllers
│       ├── database/
│       │   ├── dto/         # Data Transfer Objects
│       │   ├── entities/    # TypeORM entities
│       │   └── migrations/  # DB migrations
│       ├── enums/           # Enums
│       ├── middlewares/     # Express middlewares
│       ├── routes/          # API routes
│       ├── services/        # Business logic
│       └── utils/           # Utility helpers
│
└── frontend/
    └── src/
        ├── components/      # Reusable UI components
        ├── hooks/           # Custom React hooks
        ├── layout/          # Page layouts
        ├── lib/             # API calls & utilities
        ├── pages/           # App pages
        │   ├── auth/        # Sign in / Sign up
        │   ├── availability/# Availability settings
        │   ├── event_type/  # Event type management
        │   ├── external_page/ # Public booking page
        │   ├── integrations/# Calendar integrations
        │   └── meeting/     # Meetings list
        ├── routes/          # Route definitions
        ├── store/           # Zustand store
        └── types/           # TypeScript types
```

---

## ⚙️ Getting Started

### Prerequisites

- Node.js v18+
- PostgreSQL database (or [Supabase](https://supabase.com) free tier)
- Google OAuth credentials ([Google Cloud Console](https://console.cloud.google.com))

---

### 1. Clone the repository

```bash
git clone https://github.com/waghabhishek501/Calender-Scheduling-Platform.git
cd Calender-Scheduling-Platform
```

---

### 2. Backend Setup

```bash
cd backend
npm install
```

Create your `.env` file:

```bash
cp .env.example .env
```

Fill in the values in `.env`:

```env
PORT=8000
NODE_ENV=development

DATABASE_URL="postgresql://user:password@host:5432/dbname"

JWT_SECRET="your_jwt_secret"
JWT_EXPIRES_IN="1d"

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI="http://localhost:8000/api/integration/google/callback"

FRONTEND_ORIGIN=http://localhost:5173
FRONTEND_INTEGRATION_URL="http://localhost:5173/app/integrations"
```

Run database migrations:

```bash
npm run db:migrate
```

Start the development server:

```bash
npm run dev
```

Backend runs on: `http://localhost:8000`

---

### 3. Frontend Setup

```bash
cd frontend
npm install
```

Create your `.env` file:

```bash
cp .env.example .env
```

Fill in the values in `.env`:

```env
VITE_APP_ORIGIN="http://localhost:5173"
VITE_API_BASE_URL="http://localhost:8000/api"
```

Start the development server:

```bash
npm run dev
```

Frontend runs on: `http://localhost:5173`

---

## 📜 Backend Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server with hot reload |
| `npm run build` | Compile TypeScript to JS |
| `npm run start` | Run compiled production build |
| `npm run db:migrate` | Run pending migrations |
| `npm run db:revert` | Revert last migration |
| `npm run db:generate` | Generate a new migration |
| `npm run db:drop` | Drop the entire schema |

---

## 📜 Frontend Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

---

## 🔑 Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project
3. Enable **Google Calendar API**
4. Go to **Credentials** → Create **OAuth 2.0 Client ID**
5. Add authorized redirect URI: `http://localhost:8000/api/integration/google/callback`
6. Copy the **Client ID** and **Client Secret** into your backend `.env`

---

## 🤝 Contributing

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
