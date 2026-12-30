# EduConnect AI

A full-stack education marketplace platform that connects teachers and students. Instructors publish courses, quizzes, assignments and eBooks through an admin-approved workflow; students enroll, learn and earn certificates; the platform handles payments through Pakistani gateways with verified webhooks, real-time notifications, and role-based dashboards.

**Stack:** React 19 + Vite · Node.js + Express 5 · MongoDB (Mongoose 9) · JWT auth · SSE real-time notifications · Vitest / Playwright

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Tech Stack](#tech-stack)
4. [Project Structure](#project-structure)
5. [Getting Started](#getting-started)
6. [Configuration](#configuration)
7. [Running the Application](#running-the-application)
8. [Roles & Access](#roles--access)
9. [Core Workflows](#core-workflows)
10. [API Reference](#api-reference)
11. [Testing](#testing)
12. [Security](#security)
13. [Payments](#payments)
14. [Deployment](#deployment)

---

## Overview

EduConnect AI is a three-role learning marketplace:

- **Teachers** author content (courses, lessons, curricula, quizzes, assignments, eBooks) and submit it for review. Once approved and published, they track student progress, quiz analytics, sales and earnings from their dashboard.
- **Students** browse the marketplace, enroll in published courses, complete lessons, attempt quizzes, submit assignments, buy eBooks, and receive certificates — with progress tracked end-to-end.
- **Admins** operate the platform: content approval (with revision notes), teacher identity (CNIC) verification, support tickets, moderation, audit logs and analytics.

Every notification (content review decisions, support ticket updates, quiz activity) is stored in MongoDB and delivered live over Server-Sent Events.

---

## Features

### Teacher
- **Dashboard** — enrolled students, published courses, sales in PKR, average rating, course performance and student progress charts
- **Course management** — full CRUD with revision history (optimistic locking via `If-Match`), submit for approval, resubmit after feedback
- **Lessons & Curriculum Builder** — structured lesson authoring attached to courses
- **My PDF & eBooks** — publish eBooks through the same approval workflow as courses
- **Course Quizzes** — MCQ builder with passing score and optional time limit, publish/unpublish control, per-quiz roster (attempted / not attempted / average score), score distribution and monthly attempt trends
- **Course Assignments** — create assignments, review student submissions
- **Learning Analytics & Sales** — enrollments, gross / net revenue (after platform commission), completion rate, sales trend, top performing courses, auto-generated insights
- **Earnings** — verified orders and payout-ready balance, net of commission
- **Identity verification** — CNIC submission, admin review, verified badge across the platform
- **Notification center** — full-page plus dropdown views, mark as read, delete, deep links into the dashboard

### Student
- Marketplace course discovery (search, categories, ratings)
- Course enrollment and lesson player with progress tracking
- Timed MCQ quizzes with instant scoring; the latest attempt counts toward averages
- Assignment submissions with instructor visibility
- Certificates upon course completion
- eBook store with wishlist and purchase history
- Q&A discussions and course reviews
- AI Tutor, research workspace, study planner, topic mastery
- Support tickets with live status notifications

### Admin
- Content approval queue — approve / reject (with revision notes) / return / publish / unpublish
- Teacher identity verification queue
- Support ticket management (assignment, priority, status — requesters are notified)
- Moderation: user reports and appeals
- Platform analytics with pending-action counters
- Full audit log of admin actions

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, React Router 7, Vite 8, lucide-react, custom SVG charts |
| Backend | Node.js, Express 5, Mongoose 9, Zod request validation |
| Authentication | JWT in httpOnly cookies, bcrypt password hashing |
| Realtime | Server-Sent Events; optional Redis pub/sub for multi-instance fan-out |
| Payments | JazzCash, Easypaisa, Safepay — hosted checkout with HMAC-verified webhooks |
| File uploads | Multer (thumbnails, course files, CNIC documents) |
| Email | Nodemailer (password recovery) |
| Testing | Vitest + Testing Library, `node --test`, Playwright E2E |

---

## Project Structure

```
educonnect-ai/
├── backend/
│   ├── src/
│   │   ├── controllers/      # auth, content, quiz, assignment, analytics,
│   │   │                     # payments, admin, support, moderation
│   │   ├── models/           # 30+ Mongoose models
│   │   │                     # (Student, Teacher, Admin, Course, Order, …)
│   │   ├── routes/           # /api route definitions per domain
│   │   ├── services/         # contentService, notificationService,
│   │   │                     # auditService, payment adapters, quizRules
│   │   ├── middleware/       # auth guard, role guards, rate limiting
│   │   ├── app.js            # Express wiring (helmet, CORS, routes)
│   │   └── server.js         # HTTP + SSE entry point
│   ├── tests/                # 25 backend workflow test suites
│   └── .env.example          # environment template
├── frontend/
│   ├── src/
│   │   ├── pages/            # auth, recovery, marketplace,
│   │   │                     # dashboards/ (Student, Teacher)
│   │   ├── components/
│   │   │   ├── admin/        # approval, verification, support, moderation
│   │   │   ├── teacher/      # shared teacher header & overview
│   │   │   ├── student/      # student views & widgets
│   │   │   ├── quizzes/      # quiz builder & player (teacher + student)
│   │   │   ├── analytics/    # LearningAnalytics, InstructorAnalytics
│   │   │   ├── books/        # eBook hub
│   │   │   ├── notifications/# notification center + SSE client
│   │   │   └── …              # marketplace, curriculum, assignments, …
│   │   └── utils/            # api client, contentApi, quizApi, paymentFlow
│   └── scripts/              # css-audit tooling
├── tests/e2e/                # Playwright specs (auth, smoke, security)
└── playwright.config.cjs
```

---

## Getting Started

### Prerequisites

- Node.js 18+ (Node 20 recommended)
- MongoDB 6+ running locally or a MongoDB Atlas cluster
- npm

### Installation

```bash
# 1. Clone
git clone https://github.com/<your-username>/educonnect-ai.git
cd educonnect-ai

# 2. Backend
cd backend
npm install
cp .env.example .env        # then fill in the values (see Configuration)

# 3. Frontend
cd ../frontend
npm install
```

---

## Configuration

Copy `backend/.env.example` → `backend/.env` and set the following. **Never commit `.env`.**

| Variable | Required | Description |
|---|---|---|
| `PORT` | no | Backend port (default `5000`) |
| `MONGO_URI` | yes | MongoDB connection string |
| `JWT_SECRET` | yes | 32+ byte random secret |
| `CLIENT_ORIGIN` | no | Frontend origin for CORS (default `http://localhost:5173`) |
| `SESSION_HOURS` | no | Session lifetime in hours, 0–168 (default `12`) |
| `NODE_ENV` | no | `development` / `production` |
| `MARKETPLACE_CURRENCY` | no | Default `PKR` |
| `PLATFORM_COMMISSION_RATE` | no | Platform cut per sale (default `0.2`) |
| `PAYMENT_MODE` | payments | `sandbox` for provider test environment, `live` for production |
| `PAYMENTS_LIVE_ENABLED` | live | Must be `true` before live charges are accepted |
| `PAYMENT_WEBHOOK_SECRET` | payments | HMAC secret for webhook signature verification |
| `JAZZCASH_MERCHANT_ID` / `JAZZCASH_PASSWORD` / `JAZZCASH_INTEGRITY_SALT` | payments | JazzCash merchant credentials |
| `EASYPAISA_STORE_ID` / `EASYPAISA_MERCHANT_CREDENTIALS` | payments | Easypaisa merchant credentials |
| `SAFEPAY_API_KEY` / `SAFEPAY_API_SECRET` / `SAFEPAY_WEBHOOK_SECRET` | payments | Safepay API credentials |
| `*_INTEGRATION_VERIFIED` | live | Flip to `true` only after a successful end-to-end run against the provider |
| `REDIS_URL` | no | Redis for multi-instance SSE fan-out (single instance works without it) |

Generate a strong JWT secret:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

---

## Running the Application

### Development

```bash
# Terminal 1 — backend
cd backend
npm run dev                 # nodemon with auto-reload

# Terminal 2 — frontend
cd frontend
npm run dev                 # Vite dev server → http://localhost:5173
```

### Production

```bash
# Backend
cd backend
npm start                   # node src/server.js (run under pm2/systemd)

# Frontend — build & serve statically
cd frontend
npm run build               # outputs to dist/
npm run preview             # or serve dist/ through nginx / a static host
```

Point `CLIENT_ORIGIN` / `FRONTEND_PUBLIC_URL` / `BACKEND_PUBLIC_URL` at your public HTTPS domains before going live.

| App | URL |
|---|---|
| Marketplace | `http://localhost:5173/` |
| Student dashboard | `http://localhost:5173/student/dashboard` |
| Teacher dashboard | `http://localhost:5173/teacher/dashboard` |
| Admin panel | `http://localhost:5173/admin` |
| Health check | `http://localhost:5000/api/health` |

---

## Roles & Access

Accounts are created through the registration page with a role selector (Student / Teacher).

- **Students and teachers** get full dashboard access immediately after registration; content authored by teachers becomes visible to students only after admin approval and publication.
- **Teacher identity verification** (CNIC) is submitted from the teacher dashboard and reviewed by an admin; the verified badge appears once approved.
- **Admin accounts** are provisioned by the platform operator during deployment (first-admin setup at `/dev/admin-setup`, which should be disabled or protected in production).

---

## Core Workflows

### Content approval
1. Teacher creates a course or eBook (draft) and submits it for review.
2. Admin approves (auto-publish), rejects with revision notes, returns, or unpublishes.
3. The teacher receives a real-time notification with the decision and the revision notes, linking back to the content.
4. Rejected content shows the notes inline; the teacher edits and resubmits.

### Quiz lifecycle
Teacher builds MCQs → sets passing score / time limit → publishes → enrolled students attempt → latest attempt per student drives averages → roster, score distribution and attempt trends update live.

### Purchase & earnings
Student checkout → provider-hosted payment → HMAC-verified webhook → order recorded → student enrolled / purchase granted → teacher earnings credited net of commission → platform analytics updated.

---

## API Reference

All endpoints are mounted under `/api` (see `backend/src/app.js`).

| Route | Prefix | Covers |
|---|---|---|
| `authRoutes` | `/api/auth` | register, login, logout, session, forgot/reset password, profile |
| `contentRoutes` | `/api/content` | courses & books CRUD, submission, admin review, lessons, enrollment |
| `quizRoutes` | `/api/quizzes` | quizzes, sessions, attempts |
| `assignmentRoutes` | `/api/assignments` | assignments and submissions |
| `learningRoutes` | `/api/learning` | lesson progress, certificates, learning paths |
| `marketplaceRoutes` | `/api/marketplace` | catalog, cart, orders, teacher directory |
| `paymentGatewayRoutes` | `/api/payments` | checkout initiation, provider adapters |
| `paymentWebhookRoutes` | `/api/payments/webhook` | signature-verified provider webhooks |
| `notificationRoutes` | `/api/notifications` | list / read / delete + `stream` (SSE) |
| `analyticsRoutes` | `/api/analytics` | teacher analytics and earnings summaries |
| `adminRoutes` | `/api/admin` | approval queues, verification, platform data |
| `supportTicketRoutes` | `/api/support` | support tickets and status updates |
| `moderationRoutes` | `/api/moderation` | reports and appeals |
| `researchRoutes` | `/api/research` | research workspace records |
| `recommendationRoutes` | `/api/recommendations` | course recommendations |
| `teacherVerificationRoutes` / `studentVerificationRoutes` | `/api/verification` | identity verification submissions |
| `teacherDirectoryRoutes` | `/api/teachers` | public teacher directory |
| `healthRoutes` | `/api/health` | service health probe |

---

## Testing

```bash
# Backend — 25 workflow suites
cd backend
npm test

# Frontend — unit & component tests
cd frontend
npm test                    # vitest run
npm run test:watch

# End-to-end (backend + frontend running)
npx playwright install      # first time only
npm run test:e2e
```

The backend suite covers auth, content workflow, quizzes, assignments, analytics, marketplace checkout, payment gateways, notifications and admin flows.

---

## Security

- bcrypt password hashing; JWT sessions in **httpOnly cookies**
- helmet security headers, CORS locked to the frontend origin
- express-rate-limit on authentication and sensitive routes (counters persisted in MongoDB)
- Zod schema validation on every request body; Mongo ObjectId checks on every ID parameter
- HMAC signature verification on all payment webhooks
- Optimistic concurrency (`If-Match` revision numbers) prevents lost updates on content edits
- Admin actions written to a tamper-evident audit log
- File uploads type- and size-checked via Multer

---

## Payments

Three Pakistani gateways are integrated — **JazzCash**, **Easypaisa** and **Safepay** — using hosted checkout pages so card data never touches the application. Every webhook is HMAC-verified before an order is recorded.

Each provider is gated behind an explicit verification switch:

1. Run a full end-to-end purchase against the provider's test environment (`PAYMENT_MODE=sandbox`).
2. Confirm endpoints, field sets and callback formats against the official merchant documentation.
3. Set `*_INTEGRATION_VERIFIED=true`.
4. Switch `PAYMENT_MODE=live` and `PAYMENTS_LIVE_ENABLED=true`.

Commission is configurable via `PLATFORM_COMMISSION_RATE`; teacher earnings are credited net of commission at webhook time.

---

## Deployment

1. Provision MongoDB (Atlas or self-hosted) and set `MONGO_URI`.
2. Set a strong `JWT_SECRET`, `CLIENT_ORIGIN`, `FRONTEND_PUBLIC_URL` and `BACKEND_PUBLIC_URL` on your public HTTPS domain.
3. `npm start` the backend behind a reverse proxy (nginx) with HTTPS; run under pm2 or systemd for resilience.
4. `npm run build` the frontend and serve `dist/` statically.
5. For multi-instance deployments, set `REDIS_URL` so SSE notifications fan out across instances.
6. Complete the payment go-live checklist above before enabling live charges.
7. Keep `.env`, `uploads/` and `dist/` out of version control via `.gitignore`.
