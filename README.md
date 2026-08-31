# Skillify — AI-Powered Online Course Marketplace

A full-stack e-learning platform where instructors publish paid video courses and learners
discover them through **semantic (vector) search** instead of keyword matching, get help from a
**RAG chatbot** that recommends real courses from the catalogue, and take timed quizzes with
automatic grading.

Built as a university team project (4 developers, ~3 months, 193 commits, Jira-style
`SK-*` branch workflow with pull-request review).

| | |
|---|---|
| **Type** | Team project — 4 developers |
| **Duration** | Jan 2025 – Apr 2025 |
| **Original repository** | [ketamean/skillify](https://github.com/ketamean/skillify) |
| **My commits** | 25 of 193 |

---

## Table of contents

- [Highlights](#highlights)
- [Feature overview](#feature-overview)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [AI subsystem in detail](#ai-subsystem-in-detail)
- [Data model](#data-model)
- [API surface](#api-surface)
- [Repository layout](#repository-layout)
- [Running locally](#running-locally)
- [My contributions](#my-contributions)
- [Engineering notes](#engineering-notes)

---

## Highlights

- **Vector semantic search** — course descriptions are embedded with Google
  `text-embedding-004` and stored in a `pgvector` column; queries are embedded at request time
  and matched with a Postgres RPC (`match_courses`) using cosine similarity with a tunable
  threshold. A learner searching *"I want to build websites"* finds a React course that never
  contains that phrase.
- **Two-stage RAG chatbot** — the assistant first runs an **intent-classification pass** to
  decide whether the message is specific enough to search on, or whether it needs to ask a
  clarifying question. Only specific requests trigger retrieval, which keeps the bot from
  hallucinating recommendations from vague prompts.
- **AI course autofill** — instructors upload a PDF or video; Gemini reads the file straight
  from Supabase Storage (via the Files API) and drafts the title and description, cutting the
  manual work of publishing a course.
- **Row-level security by design** — the schema is split into a `public` schema (client-readable
  through Supabase) and a `private` schema (server-only: quiz answers, documents, coupons), with
  an explicit `grantSelectColumns.sql` controlling column-level access.
- **Real payments** — Stripe Checkout with server-side session creation and a redirect handler,
  plus an instructor-managed coupon system (percentage/fixed discounts, expiry, usage caps).

## Feature overview

### Learner
- Register / login via Supabase Auth with e-mail confirmation tokens
- Browse courses by topic, keyword, or natural-language semantic search
- Course detail page: curriculum, instructor profile, description sections, pricing
- Stripe checkout with coupon redemption
- **My Learning** — enrolled courses and progress
- **Course content player** — streamed video (`react-player`), downloadable documents,
  per-material comment threads
- **Quizzes** — multiple-choice and multi-select, server-enforced countdown timer, submission,
  auto-grading, result breakdown, attempt history and statistics
- Profile management with avatar upload

### Instructor
- Instructor application flow (`accepted` flag gate-keeps publishing)
- Course editor with **drag-and-drop curriculum ordering** (`@dnd-kit`)
- Upload videos and documents to Supabase Storage
- AI autofill for material titles/descriptions
- Quiz builder
- Coupon management dashboard (CRUD, expiry, max-usage)

## Architecture

```
┌──────────────────────────────┐
│  Frontend — React 19 + Vite  │
│  Tailwind 4 · shadcn/Radix   │
│  React Router 7 · Axios      │
└───────┬──────────────┬───────┘
        │ REST         │ Supabase JS (auth + storage)
        ▼              ▼
┌────────────────────┐  ┌──────────────────────────────┐
│ Express 4 + TS API │  │  Supabase                    │
│                    │  │  ├─ Auth (JWT, cookies)      │
│  controllers/      │◄─┤  ├─ Storage (video/doc/img)  │
│  routes/           │  │  └─ PostgreSQL + pgvector    │
│  services/         │  │     ├─ public.*  (readable)  │
│  middlewares/      │  │     └─ private.* (server)    │
└───┬────────────┬───┘  └──────────────────────────────┘
    │            │
    ▼            ▼
┌─────────┐  ┌────────────────────────┐
│ Stripe  │  │ Google Gemini          │
│ Checkout│  │ ├─ text-embedding-004  │
└─────────┘  │ ├─ chat / intent       │
             │ └─ file understanding  │
             └────────────────────────┘
```

**Request flow for semantic search:**

1. `POST /api/search` with `{ query }`
2. Backend embeds the query (`text-embedding-004`, `taskType: SEMANTIC_SIMILARITY`)
3. `supabase.rpc("match_courses", { query_embedding, match_threshold: 0.5, match_count: 20 })`
4. Postgres computes cosine distance against the `courses.embedding` vector column
5. Rows are joined with instructor names and returned as a ranked list

Embeddings are backfilled offline by `npm run gen-embed`, which scans for
`courses WHERE embedding IS NULL` and fills them in — so adding a course does not block on an
AI call.

## Tech stack

### Frontend
| Concern | Choice |
|---|---|
| Framework | React 19 |
| Build tool | Vite 6 + `@vitejs/plugin-react-swc` |
| Language | TypeScript 5.7 |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`), `tw-animate-css` |
| Components | Radix UI primitives (Dialog, Switch), shadcn-style `components.json`, `class-variance-authority`, `tailwind-merge` |
| Routing | React Router 7 |
| HTTP | Axios (central instance in `src/config/axios.ts`) |
| Auth state | React Context (`AuthContext`) + `ProtectedRoute` guard |
| Media | `react-player` |
| Drag & drop | `@dnd-kit/sortable`, `@dnd-kit/modifiers` |
| Icons | Lucide, FontAwesome, react-icons |
| Notifications | Sonner |
| Sanitisation | DOMPurify (rendered Markdown course descriptions) |
| Theming | `next-themes` |
| Linting | ESLint 9 flat config + `typescript-eslint` + react-hooks + react-refresh |

### Backend
| Concern | Choice |
|---|---|
| Runtime | Node.js + TypeScript 5.8 |
| Framework | Express 4 |
| Dev loop | `nodemon` + `ts-node-dev`; scripts run with `tsx` |
| Database client | `@supabase/supabase-js`, `pg` |
| Auth | Supabase Auth JWT verified in a `checkAuth` middleware, `cookie-parser` |
| File upload | Multer (memory storage) → Supabase Storage |
| Payments | Stripe Node SDK (Checkout Sessions) |
| AI | `@google/genai` (Gemini) |
| Markdown | `marked` (course description parsing) |
| CORS | Regex-scoped origin allow-list with credentials |

### Data & infrastructure
- **PostgreSQL** via Supabase, with the `pgvector` extension for embedding search
- **Supabase Storage** buckets for course videos, documents, avatars and the `aiautofill` staging bucket
- **SQL setup scripts** kept in version control: `tables.sql`, `enums.sql`, `functions.sql`,
  `indexes.sql`, `grantSelectColumns.sql`
- **CSV seeders** (13 files) for reproducible demo data

## AI subsystem in detail

| Capability | File | Model | Notes |
|---|---|---|---|
| Semantic course search | `Backend/controllers/searchController.ts` | `text-embedding-004` | Query-time embedding → `match_courses` RPC, threshold 0.5, top-20 |
| Embedding backfill | `Backend/scripts/generateEmbedding.ts` | `text-embedding-004` | Batch job over `courses WHERE embedding IS NULL` |
| Chatbot intent routing | `Backend/controllers/chatController.ts` | Gemini chat | Classifies **SEARCH** vs **CLARIFY** before retrieving |
| Chatbot answer synthesis | `Backend/controllers/chatController.ts` | Gemini chat | Grounds the reply in retrieved course rows |
| Document autofill | `Backend/controllers/aiAutofillController.ts` | Gemini file understanding | Downloads PDF from Supabase Storage, uploads to Files API, extracts title + description |
| Video autofill | `Backend/controllers/aiAutofillController.ts` | Gemini file understanding | Same flow for video materials |

The intent-classification prompt explicitly enumerates what counts as searchable
(named topics, named skills, named tools) versus what needs clarification — a cheap guard that
avoids running a vector search on *"hi, what should I learn?"*.

## Data model

Split across two Postgres schemas for security:

**`public`** (client-readable via Supabase, column-filtered)

| Table | Purpose |
|---|---|
| `learners`, `instructors` | Profiles, 1:1 with `private.users`; `instructors.accepted` gates publishing |
| `courses` | Catalogue + `embedding` vector; constraints on name/description length, `fee >= 0` |
| `coursedescriptions` | Rich description sections (header + Markdown content) |
| `coursematerials` | Polymorphic base row; `MaterialType` enum splits into video/document/quiz |
| `coursevideos` | Video link + thumbnail, `is_public` preview flag |
| `topics`, `courserelatedtopics` | Many-to-many taxonomy |
| `learnerenrolments` | Enrolment join table |
| `coursestatus` | Draft / published / archived lookup |

**`private`** (service-role only)

| Table | Purpose |
|---|---|
| `users` | Account type + `UserAccountStatus`, FK to `auth.users` |
| `coursedocuments` | Signed-URL document links |
| `coursequizzes` | Quiz metadata incl. `duration` (minutes) |
| `coursequizdetails` | Questions, `QuizQuestionType`, `choices text[]` |
| `coursematerialcomments` | Comment threads |
| `coupons` | Discount type/value, expiry, `max_n_usage`, unique code |

Enums: `UserType`, `UserAccountStatus`, `MaterialType`, `QuizQuestionType`, `CouponDiscountType`.
Every table carries `CHECK` constraints for length and range validation at the database level
rather than relying only on application code.

## API surface

Mounted at `/api` (auth-protected routes go through `checkAuth`) and `/service`.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/search` | Vector semantic search |
| `GET` | `/api/search/keyword` | Classic keyword search |
| `GET` | `/api/search/topic/:topicId` | Browse by topic |
| `GET` | `/api/search/topic-name/:topicId` | Topic label lookup |
| `POST` | `/api/ai/chat` | RAG chatbot turn |
| `POST` | `/api/ai/fill/document` | AI autofill from a PDF |
| `POST` | `/api/ai/fill/video` | AI autofill from a video |
| `GET` | `/api/:course_id` | Course content tree |
| `PUT` | `/api/` | Save course content (instructor) |
| `GET` | `/api/:course_id/instructor` | Instructor profile for a course |
| `POST` | `/api/:course_id/materials/:material_id/comments` | Add comment |
| `GET` | `/api/quizz/:quiz_id` | Quiz statistics |
| `GET` | `/api/quizz/myquiz/:user_id` | A learner's quiz history |
| `POST` | `/api/quizz/:quiz_id` | Submit a quiz attempt |
| `GET` | `/api/coupons` · `/instructor/:instructorId` | List coupons |
| `POST` | `/api/coupons` · `/apply` | Create / redeem coupon |
| `PUT` `DELETE` | `/api/coupons/:id` | Update / delete coupon |
| `POST` | `/api/create-checkout-session` | Stripe Checkout session |
| `GET` | `/service/stripe` | Stripe redirect handler |

## Repository layout

```
skillify/
├── Backend/
│   ├── index.ts                     # Express bootstrap, CORS, route mounting
│   ├── config/database/
│   │   ├── client.ts                # pg pool
│   │   ├── supabase.ts              # service-role Supabase client
│   │   └── setupQueries/            # tables · enums · functions · indexes · grants (SQL)
│   ├── controllers/                 # auth · course · quizz · search · chat · coupon · aiAutofill · service
│   ├── routes/                      # one router per domain, aggregated in routes/index.ts
│   ├── middlewares/                 # checkAuth (JWT) · multer (uploads)
│   ├── services/stripe.ts
│   ├── scripts/                     # generateEmbedding · testEmbedding
│   ├── seeders/                     # 13 CSV fixtures
│   └── utils/                       # filePathToLink · mdTextParser
└── Frontend/
    ├── vite.config.ts · components.json · eslint.config.js
    └── src/
        ├── App.tsx · main.tsx · supabaseClient.tsx
        ├── config/axios.ts
        ├── context/AuthContext.tsx
        ├── components/              # shared UI + ChatBot · VideoPlayer · CourseCard · ProtectedRoute
        ├── pages/                   # Homepage · Login · Register · SearchPage · TopicsPage
        │                            # CoursePage · CourseContent · CourseUpload · CourseEdit
        │                            # MyLearning · MyQuiz · Profile · Instructor · InstructorCouponPage
        ├── lib/ · utils/            # cn() helper · genPrompts · DOM helpers
        └── assets/
```

## Running locally

**Prerequisites:** Node.js 18+, a Supabase project with the `vector` extension enabled,
a Google AI Studio API key, and a Stripe test account.

```bash
git clone https://github.com/xiao-honsu/skillify.git
cd skillify
```

### 1. Database

In the Supabase SQL editor, run the scripts in `Backend/config/database/setupQueries/` in order:

```
enums.sql → tables.sql → functions.sql → indexes.sql → grantSelectColumns.sql
```

Then import the CSVs from `Backend/seeders/` for demo data.

### 2. Backend

```bash
cd Backend
npm install
```

Create `Backend/.env`:

```env
PORT=3000
SUPABASE_URL=https://<project>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
GEMINI_API_KEY=<google-ai-studio-key>
STRIPE_SECRET_KEY=<stripe-test-key>
```

```bash
npm run dev          # nodemon on :3000
npm run gen-embed    # one-off: backfill course embeddings
```

### 3. Frontend

```bash
cd ../Frontend
npm install
```

Create `Frontend/.env`:

```env
VITE_SUPABASE_URL=https://<project>.supabase.co
VITE_SUPABASE_PUBLIC_KEY=<anon-key>
```

```bash
npm run dev          # Vite on :5173
```

The backend CORS policy accepts any `http://localhost:<port>` origin with credentials, so the
Vite dev server works out of the box.

## My contributions

I worked across the stack, owning the **course-consumption and assessment experience** plus part
of the shared component library.

**Learning experience**
- `CourseContent` page — the video/document/quiz player shell, including storing and resolving
  video links from the database and gating access by enrolment
- `MyLearning` — the learner's enrolled-course dashboard
- Document download flow and material access rules

**Quiz system (end-to-end)**
- `quizzController.ts` + `quizzRoutes.ts` — attempt submission, auto-grading, per-quiz statistics
  and a learner's attempt history
- `MyQuiz` and `QuizDetailPage` — quiz listing, the countdown timer, submission, completion state
  and the result/statistics view

**Profile & home**
- Full-stack user profile (frontend form + backend endpoints)
- Homepage backend data aggregation

**Shared component library**
- `TextInput` and `Dropdown` — the reusable form primitives used across the app
- `VideoPlayer` component

Contribution history is preserved in the git log of this repository
(`git log --author="vohoangduc3012@gmail.com"`).

**Team:** Trương Thanh Toàn ([@ketamean](https://github.com/ketamean)) ·
Phạm Thanh Vinh ([@vicyan1611](https://github.com/vicyan1611)) ·
Nguyễn Ngô Ngọc Như ([@ngocnhu100](https://github.com/ngocnhu100)) ·
Võ Hoàng Đức ([@xiao-honsu](https://github.com/xiao-honsu))

## Engineering notes

Things this codebase does well, and things I would change with hindsight:

**Good**
- Database-level integrity: length/range `CHECK` constraints and FK cascades instead of
  trusting the API layer
- The `public`/`private` schema split makes "what can a browser read?" an explicit, auditable
  decision rather than an accident
- Offline embedding backfill keeps AI latency out of the write path
- Intent classification before retrieval — a genuinely useful RAG guard rail

**Would change**
- `Frontend/.env` is committed. It only contains the Supabase **anon** key and project URL, both
  of which ship inside the client bundle by design, but it should still be gitignored with a
  `.env.example` in its place.
- No automated tests — the `test` script is a placeholder. Given the quiz grading logic, unit
  tests around scoring and timing would have been the highest-value addition.
- `routes/index.ts` mounts the authenticated router at `/`, which makes the URL space harder to
  reason about than an explicit `/courses` prefix would.
- Error handling is per-controller `try/catch`; a shared Express error middleware would remove a
  lot of duplication.

---

*Course project — Faculty of Information Technology, VNUHCM University of Science.
Forked for portfolio purposes from [ketamean/skillify](https://github.com/ketamean/skillify);
full commit history and original authorship preserved.*
