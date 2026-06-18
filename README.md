# Event Ticket Booking

MERN app for reserving and booking event seats. Users pick seats, get a 10-minute hold, then confirm the booking.

## Stack

- **Backend:** Node.js, Express, MongoDB, Mongoose, JWT, cron
- **Frontend:** React 19, TypeScript, Vite, React Query, Axios

## Prerequisites

- Node.js 20+
- MongoDB Atlas account (or local MongoDB 4.4+ with replica set for transactions)

## Database setup (MongoDB Atlas)

1. Create a free cluster at [mongodb.com/atlas](https://www.mongodb.com/atlas).
2. **Database Access** → add a user with password.
3. **Network Access** → add your IP (or `0.0.0.0/0` for local dev).
4. **Connect** → Drivers → copy the connection string.
5. Replace `<password>` and set the db name:

```
mongodb+srv://USER:PASS@cluster0.xxxxx.mongodb.net/ticketapp
```

## Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://USER:PASS@cluster0.xxxxx.mongodb.net/ticketapp
JWT_SECRET=use-a-long-random-string-here
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

Reset events/seats/reservations (keeps user accounts):

```bash
npm run seed
```

Start API:

```bash
npm run dev
```

Runs at `http://localhost:5000`.

## Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

Optional `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

## How to test the flow

1. Register / log in.
2. Open an event → click green seats.
3. **Reserve for 10 min** → countdown banner appears.
4. Refresh the page → timer and seats should still be there.
5. **Confirm booking** → seats turn red (booked).
6. **Cron Logs** in the nav shows expired-hold cleanup entries.

## API

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/auth/register` | No | Register |
| POST | `/api/auth/login` | No | Login |
| POST | `/api/auth/logout` | No | Logout |
| GET | `/api/auth/me` | Yes | Current user |
| GET | `/api/events` | No | List events |
| GET | `/api/events/:id` | No | Event + seats |
| GET | `/api/reservations/active/:eventId` | Yes | Active hold |
| POST | `/api/reserve` | Yes | Hold seats (10 min) |
| POST | `/api/bookings` | Yes | Confirm booking |
| GET | `/api/logs` | Yes | Cron cleanup logs |

## Data models

**Event** — name, date, venue, totalSeats  
**Seat** — eventId, seatNumber, status (`available` | `reserved` | `booked`)  
**Reservation** — userId, eventId, seatNumbers, expiresAt  

## Design decisions

### Double-booking prevention

Reserve and confirm both use **MongoDB transactions**. Each seat update uses a conditional filter (`status: 'available'` on reserve, `status: 'reserved'` + matching `reservedBy` on confirm). If any update fails, the transaction aborts.

A **cron job** runs every minute to release expired holds and log the cleanup.

### Reservation timer

The timer is driven by the server `expiresAt` timestamp, not client-side state. On page load the frontend calls `/api/reservations/active/:eventId` to restore the countdown after refresh or re-login.

## Assumptions

- Seats are numbered 1–N in a flat grid.
- One active hold per user per event.
- Hold duration is 10 minutes.
- Cron may take up to ~60 seconds after expiry to release seats.

## Troubleshooting

| Issue | Fix |
|-------|-----|
| MongoDB connection error | Check URI, Atlas IP whitelist, credentials |
| Reserve returns 500 | Atlas free tier supports transactions; local Mongo needs a replica set |
| No events | Run `npm run seed` in backend |
| 401 on reserve | Log in first; check JWT_SECRET matches |

## Production build

```bash
cd backend && npm run build && npm start
cd frontend && npm run build && npm run preview
```
