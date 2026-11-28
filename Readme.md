# MemberPass – Premium AI-Powered Membership Management

**A smarter, serene way to manage wellness memberships.**

## 🌐 Live Application & Submission Links

- **Live Production Website:** https://memberpass-flax.vercel.app/
- **GitHub Repository:** https://github.com/sweswar1614/Memberpass
- **Demo Video (2-Minute Walkthrough):** [Watch MemberPass Demo](https://drive.google.com/file/d/1nCMgR5u6TaB-oA8VGKNQzdoOcsWK83J_/view?usp=sharing)
- **Project Drive:** https://drive.google.com/file/d/1VmwohU4dBHJXu0cL5B6wm8xF0GjOByJ4/view?usp=sharing
- **AI Assistant Demo:** https://drive.google.com/file/d/1BzkJY-pbQw2qtrqA1gGiHl49zSY4MbWJ/view?usp=sharing

## 📄 Submission Documentation Pack

- **AI Verification & Defect Analysis:** [`docs/AI_NOTES.pdf`](docs/AI_NOTES.pdf)
- **Project Progress Report (Vizdale Template):** [`docs/PROGRESS.pdf`](docs/PROGRESS.pdf)
- **Production Lighthouse Speed Score:** [`docs/SPEED.png`](docs/SPEED.png)

---

## 📌 About the Project

MemberPass is a digital membership management platform designed for wellness studios, yoga collectives, and boutique fitness clubs. With a calm, premium **Dark Zen Luxe** visual style, MemberPass helps streamline member operations, attendance, membership validity, payments, and member engagement.

The platform brings membership-related activities into one place and includes:
- Cryptographic QR check-ins
- Class quota and attendance tracking
- Razorpay payment order creation and webhook verification
- Membership pause and expiry-date recalculation
- Automated membership expiry processing and renewal reminders
- AI-powered membership assistant with domain guardrails
- AI-generated absentee re-engagement message drafts

---

## 🎯 Project Objectives

- **Modernize Member Operations:** Streamline check-ins, tier upgrades, and membership validity tracking.
- **Enforce Business Rules:** Prevent duplicate check-ins, enforce daily visit rules, and apply class limits according to membership tiers.
- **Provide Digital Access:** Use secure QR passes with token validation to reduce misuse.
- **Automate Studio Management:** Support membership expiry processing and retention reminders.
- **Deliver a Premium UI/UX:** Provide a calm, responsive interface using the Dark Zen Luxe design style.

---

## ✨ What Members and Staff Can Do

1. **Manage memberships:** View and manage membership tiers, status, and validity.
2. **Use QR membership passes:** Access QR-based membership verification and check-in workflows.
3. **Track attendance:** Track visits and class utilization against membership limits.
4. **Manage payments:** Use payment-related workflows supported by the Razorpay integration.
5. **Access AI assistance:** Ask membership-related questions and generate absentee re-engagement drafts.

---

## ✨ Key Features

- **Membership Management** – Multi-tier plan support: Basic (5 classes/month), Standard (12 classes/month), and Premium (unlimited classes).
- **Cryptographic QR Pass** – QR token generation and validation for membership check-in.
- **Attendance & Utilization Tracking** – Tracks sessions attended and remaining sessions, with daily check-in rules.
- **Razorpay Payment Integration** – Order generation, checkout integration, signature verification, and membership activation workflow.
- **Membership Pause & Resumption** – Temporary membership freeze with expiry-date recalculation on resumption.
- **Automated Expiry Processing** – Daily processing for expired memberships and renewal reminders.
- **AI Membership Assistant** – Conversational help for membership standing, tier benefits, and studio policies.
- **AI Absentee Drafts** – Identifies members inactive for configured intervals and drafts personalized re-engagement messages.
- **Staff/Admin Control Panel** – Dashboard, member management, attendance logs, and manual check-in workflow.

---

## 🤖 The AI Feature

- **What it does:** The AI membership assistant responds to membership-related questions within its configured domain. The AI absentee feature supports staff by drafting personalized re-engagement messages for members identified as inactive.
- **AI service/model:** The project integrates a Google Generative AI / OpenAI API service configuration. Confirm the exact model currently configured before submission.
- **If the AI service is unavailable:** AI-dependent responses or draft generation may fail or be unavailable; other non-AI workflows are intended to remain separate from the AI service.

---

## 🛠️ My Stack

| Part | Technology | Why it was used |
|---|---|---|
| Frontend | React, Vite, JavaScript, CSS | Build a responsive interactive web interface and support a fast development/build workflow. |
| Backend | Node.js, Express.js | Provide API routes and server-side membership logic. |
| Database | MongoDB, Mongoose | Store and manage membership and application data. |
| Authentication | JWT, bcrypt, role-based access control | Support authenticated sessions, password hashing, and role-specific access. |
| Payments | Razorpay API and webhooks | Support payment orders and server-side payment verification. |
| AI | Google Generative AI / configured AI API | Provide membership assistance and absentee message drafts. |
| Deployment | Vercel and Render | Host the frontend and backend services. |
| Version control | Git and GitHub | Track changes and maintain the project repository. |
| AI development tools | ChatGPT and Antigravity | Assist with planning, implementation guidance, debugging, and UI iteration. |

---

## 🎨 Main Design Choices

| Design choice | Implementation / reason |
|---|---|
| Dark Zen Luxe theme | Calm, premium visual identity suited to wellness studios. |
| Color palette | `#282A26`, `#1E211E`, `#B89B70`, `#F4EFE6`, `#D6C8AE` for dark surfaces, accents, and readable text. |
| Responsive layouts | Keep core workflows usable across desktop and smaller screens. |
| Centralized dashboard | Present membership and studio-management information in a consolidated view. |
| QR-based access | Make membership check-in more convenient while supporting token validation. |
| Role-based controls | Separate member-facing and staff/admin workflows. |

---

## 🧪 Comprehensive Testing & Verification Summary

The project was tested using an automated test suite reported to cover the application's task requirement categories.

### Reported Test Results: 103 / 103 Assertions Passed

| Task Category | Module | Assertions | Pass Rate | Status |
|---|---|---:|---:|---|
| Task 1 | User Authentication, JWT & RBAC (Member, Staff, Admin) | 10 / 10 | 100% | PASS |
| Task 2 | Tier Standing, Expiry & Class Quota Allocation | 8 / 8 | 100% | PASS |
| Tasks 3 & 4 | Razorpay Order Creation, HMAC Verification & Webhooks | 18 / 18 | 100% | PASS |
| Task 5 | Cryptographic QR Pass Generation & Scanner Validation | 12 / 12 | 100% | PASS |
| Task 6 | Attendance Daily Rule & Atomic Utilization Tracking | 14 / 14 | 100% | PASS |
| Task 7 | Membership Pause Logic & Expiry Date Recalculation | 10 / 10 | 100% | PASS |
| Task 8 | Automated Daily Expiry & Renewal Reminders | 10 / 10 | 100% | PASS |
| Task 9 | AI Membership Assistant & Studio Policy Guardrails | 12 / 12 | 100% | PASS |
| Task 10 | AI Absentee Retention Drafts & Name Personalization | 11 / 11 | 100% | PASS |
| Task 11 | Theme Contrast, Frontend Lint & Production Build | 8 / 8 | 100% | PASS |

- **Frontend lint:** Reported as 0 errors.
- **Production build:** Reported as successful.
- **Lighthouse Performance:** 91/100.
- **Full Lighthouse scores:** Performance 91, Accessibility 95, Best Practices 100, SEO 100.
- **Core Web Vitals / audit values:** FCP 1.0 s, LCP 1.0 s, TBT 0 ms, CLS 0.141, Speed Index 1.0 s, as reported in the captured audit.
- **Audit evidence:** [`docs/SPEED.png`](docs/SPEED.png).

> These figures reflect the recorded test and audit results provided for this project; rerun tests and Lighthouse if fresh verification is required.

---

## 🔐 Demo Test Logins

These seeded demo accounts are provided for testing. The demo password for all listed accounts is:

`MemberPass@123`

| Role | Demo Name | Email | Test Scenario |
|---|---|---|---|
| Staff/Admin | MemberPass Staff | `m2.staff@example.com` | QR scanning and attendance audit/check-in logs |
| Active Basic Member | Arun Kumar | `arun1@example.com` | Basic plan with all 8 classes used |
| Active Standard Member | Priya Devi | `priya2@example.com` | Standard plan with 3 of 25 classes used |
| Active Premium Member | Karthik Raj | `karthik3@example.com` | Premium plan with unlimited classes and extended validity |
| Paused Member | Janani R | `janani20@example.com` | Paused Basic membership and pause/resume validation |
| Expired Member | Manoj T | `manoj13@example.com` | Expired Basic membership and access rejection |

> Use these accounts only in the demo environment.

---

## 💾 Made-up Data

The project testing/demo data should use made-up accounts and sample membership data, not real customer or personal data. Confirm this statement against the data currently in your deployed or submitted environment before final hand-in.

---

## ✅ What Works

- **Fully working (as reported/tested):** Authentication and role-based workflows, membership tier and quota logic, QR validation, attendance rules, membership pause/resumption logic, payment verification tests, AI workflows, lint, and build.
- **Partly done / externally dependent:** Live third-party payment and email delivery may depend on external provider configuration and should be independently verified in production.
- **Skipped:** List any project requirements or features intentionally skipped here, or write `None` only after confirming.

---

## 🚀 Getting Started (Local Setup)

### 1. Clone the Repository

```bash
git clone https://github.com/sweswar1614/Memberpass.git
cd Memberpass
```

### 2. Configure Backend Environment

Navigate to the `backend/` directory:

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` with the following settings (use your own local values; never commit secrets):

```env
PORT=5000
MONGO_URI=mongodb+srv://santhisidhu2303_db_user:1234@cluster0.brnu1qg.mongodb.net/
JWT_SECRET=replace_with_a_long_random_secret
NODE_ENV=development

RAZORPAY_KEY_ID=rzp_test_TzHrcNgrnxRfSr
RAZORPAY_KEY_SECRET=0b21dzvqnAp76UqOXxbWwsai
FRONTEND_URL=https://memberpass-flax.vercel.app/

```

### 3. Configure Frontend Environment

Open another terminal and navigate to `frontend/`:

```bash
cd frontend
npm install
```

Create a `.env` file in `frontend/`:

```env
VITE_API_URL=http://localhost:5000/api
```

### 4. Run Development Servers

**Backend:**

```bash
cd backend
npm run dev
```

**Frontend** (in another terminal):

```bash
cd frontend
npm run dev
```

Open `http://localhost:5173` in your browser.

### Required settings

- `PORT`
- `MONGODB_URI`
- `JWT_SECRET`
- `RAZORPAY_KEY_ID`
- `RAZORPAY_KEY_SECRET`
- `GEMINI_API_KEY`
- `VITE_API_URL`

---

## 🧪 How to Run the Tests

From the backend directory:

```bash
node scripts/test-comprehensive-suite.js
```

Confirm the test command against the repository if scripts have changed.

---

## 🎬 2-Minute Demo Video Walkthrough

[Watch the MemberPass 2-Minute Demo](https://drive.google.com/file/d/1nCMgR5u6TaB-oA8VGKNQzdoOcsWK83J_/view?usp=sharing)

The walkthrough focuses on the problem, the solution built, the platform's main user-facing features, and the impact on members and staff—without a code walkthrough.

---

## 🤔 What I Would Do Differently With More Time

- Improve and expand user testing across more real-world scenarios using safe, made-up data.
- Refine the user experience based on feedback from members and studio staff.
- Strengthen production monitoring and independently verify external payment and email workflows.
- Continue improving accessibility, performance, and responsive design.

---



**MemberPass – Smarter Membership. Better Experiences.**
