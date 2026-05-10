# UniSync — Your Campus, Synchronized

A fullstack university campus management web app built for FAST NUCES students. UniSync brings together events, clubs, announcements, real-time chat, and executive management into one unified platform.

---

## Features

- **Authentication** — Role-based login (Student / Executive) with JWT tokens
- **Events** — Browse, RSVP, save, and pay for campus events with reviews and ratings
- **Clubs** — Discover clubs, apply for membership, view open positions
- **Announcements** — Real-time announcements from club executives
- **Live Chat** — Real-time messaging via Server-Sent Events (SSE)
- **Executive Dashboard** — Club executives can manage events, members, positions, and announcements
- **Notifications** — In-app notification panel
- **PWA Ready** — Installable as a Progressive Web App (`manifest.json`)

---

## Tech Stack

### Frontend
- Vanilla HTML, CSS, JavaScript
- EmailJS (email notifications)
- Google Fonts (Inter, Outfit)

### Backend
- **Node.js** + **Express.js**
- **Supabase** (PostgreSQL database + auth)
- **JWT** (JSON Web Tokens) for authentication
- **bcryptjs** for password hashing
- **SSE** (Server-Sent Events) for real-time updates
- Deployed on **Vercel**

---

## Project Structure

```
UNISYNC/
├── index.html                  # Main app (protected, requires login)
├── login.html                  # Login / signup page
├── app.js                      # Frontend logic & API layer
├── data.js                     # Static data (events, clubs, positions)
├── style.css                   # All styles
├── manifest.json               # PWA manifest
├── logo.png                    # App logo
├── logo_shield.png             # Shield logo variant
├── vercel.json                 # Vercel deployment config
├── package.json                # Root dependencies
└── server/
    ├── server.js               # Express entry point
    ├── supabase.js             # Supabase client setup
    ├── .env                    # Environment variables (not committed)
    ├── routes/
    │   ├── auth.js             # Login, signup, token refresh
    │   ├── user.js             # User profile
    │   ├── clubs.js            # Club listing, join requests
    │   ├── events.js           # Event RSVP, payments
    │   ├── positions.js        # Open positions & applications
    │   ├── announcements.js    # Club announcements
    │   ├── chat.js             # Chat messages
    │   ├── executive.js        # Executive-only management routes
    │   └── realtime.js         # SSE real-time stream
    └── middleware/             # Auth middleware
```

---

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/ubaid96531/UNISYNC.git
cd UNISYNC
```

### 2. Install dependencies

```bash
cd server
npm install
```

### 3. Set up environment variables

Create a `.env` file inside the `server/` folder:

```env
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
JWT_SECRET=your_jwt_secret
PORT=3001
```

### 4. Run the server

```bash
cd server
node server.js
```

Open your browser at: **http://localhost:3001**

---

## API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/auth/login` | Login and get JWT |
| POST | `/api/auth/signup` | Register new user |
| GET | `/api/clubs` | List all clubs |
| GET | `/api/events` | List all events |
| POST | `/api/events/:id/rsvp` | RSVP to an event |
| GET | `/api/positions` | Open positions |
| POST | `/api/positions/:id/apply` | Apply for a position |
| GET | `/api/announcements` | Club announcements |
| GET | `/api/chat/:clubId` | Get chat messages |
| GET | `/api/realtime` | SSE stream for live updates |
| GET | `/api/health` | Server health check |

---

## Deployment

The app is configured for **Vercel** deployment via `vercel.json`. API routes are rewritten to the Express server, and all other routes serve the frontend.

```bash
vercel deploy
```

---

## Notes

- Login is required to access `index.html` — unauthenticated users are redirected to `login.html`
- The `.env` file is not committed — set up your own Supabase project
- Run `npm install` inside the `server/` folder before starting
