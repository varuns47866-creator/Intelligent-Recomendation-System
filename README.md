# IntelliLearn AI - E-Learning Recommendation Platform

IntelliLearn AI is a production-grade, AI-powered e-learning recommendation platform built as an orchestrated monorepo using **NPM workspaces** and **Turborepo** for optimal task caching. It features high-performance AI semantic vector search, real-time telemetry analytics, interactive quizzes and roadmaps, and secure admin interfaces.

---

## 🏛️ System Architecture

The following sequence diagram outlines the unified user authentication session check, semantic query routing, and telemetry event captures.

```mermaid
sequenceDiagram
    autonumber
    actor Learner as Student User
    participant App as Next.js 15 Web Client
    participant API as Next.js API Gateway
    participant Clerk as Clerk JWT Auth
    participant DB as Supabase PostgreSQL
    participant Rec as FastAPI Recommender (Port 8000)
    participant Telemetry as Telemetry (Sentry/PostHog)

    Learner->>App: Submits semantic query (e.g. "build deep learning")
    App->>API: GET /api/courses/search?query=...&semantic=true
    API->>Clerk: Validate User Session JWT Token
    Clerk-->>API: Session valid (UserId, Role)
    API->>API: Check Rate Limits (Max 120 req/min)

    rect rgb(30, 27, 75)
        note right of API: AI Semantic Search Execution
        API->>Rec: POST /search { query, limit: 20 }
        alt Recommender microservice online
            Rec->>Rec: Run query via SentenceTransformers
            Rec->>Rec: Perform cosine similarity matching using FAISS
            Rec-->>API: Return course IDs ranked by similarity score
            API->>DB: Fetch courses matching IDs (Prisma)
            DB-->>API: Return detailed course models
        else Recommender service offline
            API->>DB: Fallback to SQL contains query on keywords
            DB-->>API: Return default matching courses
        end
    end

    API->>App: Return course list & confidence match metadata
    App->>Learner: Render custom search results with glow match badges

    rect rgb(20, 24, 33)
        note right of App: Automated Background Telemetry
        App->>Telemetry: Log "$pageview" & load time metrics (PostHog)
        App->>DB: POST /api/track { activityType: "COURSE_SEARCH" }
    end
```

---

## 📁 Repository Workspaces

This monorepo leverages Turborepo to cache tasks and builds:

```
intellilearn-ai/
├── apps/
│   └── web/                     # Next.js 15 App Router client & API gateway
├── packages/
│   ├── database/                # Prisma ORM schemas, clients, and seeds
│   ├── ui/                      # Shared design system & React components
│   ├── eslint-config/           # Custom workspace linter specifications
│   └── typescript-config/       # Root TypeScript compilation configs
├── .github/
│   └── workflows/
│       └── ci-cd.yml            # GitHub Actions continuous integration pipeline
├── .husky/                      # Commit format checkers and lint hooks
├── turbo.json                   # Turborepo cache pipeline pipelines
└── package.json                 # Monorepo workspaces command configs
```

---

## 💾 Database Schema & Security

The platform utilizes **PostgreSQL** (hosted on Supabase) mapped via **Prisma ORM**. Parameterized queries are enforced natively on all operations to completely eliminate **SQL Injection** risks.

### Core Database Models

| Model              | Purpose                                       | Relations & Indexes                                       |
| :----------------- | :-------------------------------------------- | :-------------------------------------------------------- |
| **`User`**         | Stores profiles and platforms authorizations. | Connects to `Enrollments`, `Bookmarks`, `UserActivity`.   |
| **`Course`**       | Core study curriculum listings.               | Maps to `Category`, `Instructor` (`User`), and `Ratings`. |
| **`Category`**     | Course classifications slugs.                 | One-to-many relationship with `Course`.                   |
| **`Enrollment`**   | Tracks student-course enrollment states.      | Compound unique index `userId_courseId` for indexing.     |
| **`Bookmark`**     | Saves courses to student bookmarks view.      | Compound unique index `userId_courseId`.                  |
| **`Rating`**       | Stores student feedback and stars scores.     | Links user reviews to courses (1-5 values).               |
| **`Notification`** | Tracks notification streams.                  | Indexed on `userId` (polled on client).                   |
| **`UserActivity`** | clickstream telemetry event logger.           | Stores event context JSON data (`metadata`).              |

---

## 🔌 API Reference Manual

The platform's API handles authentication, advanced search, and admin dashboard telemetry aggregates.

### 1. Course Discovery APIs

#### `GET /api/courses/search`

Retrieves courses filtered by category, difficulty level, and sorting, using either keyword contains search or FastAPI semantic vector indexes.

- **Parameters:**
  - `query` (string, max 100): Search term.
  - `category` (string): Slug category name (or `all`).
  - `level` (string): `BEGINNER` \| `INTERMEDIATE` \| `ADVANCED` \| `all`.
  - `sort` (string): `relevance` \| `price-asc` \| `price-desc` \| `title-asc` \| `title-desc`.
  - `semantic` (boolean): Toggle vector semantic similarity matching.
  - `page` (number): Pagination page index.
  - `limit` (number): Items per page.
- **Headers:**
  - `Cache-Control`: `public, s-maxage=10, stale-while-revalidate=5`
- **Response Format:**
  ```json
  {
    "courses": [
      {
        "id": "c120a831...",
        "title": "Introduction to NLP",
        "description": "Design and train transformer networks...",
        "level": "ADVANCED",
        "price": 89.99,
        "confidenceScore": 0.98,
        "reason": "Semantic match score: 98% based on query keywords.",
        "category": { "name": "Artificial Intelligence & ML", "slug": "ai-machine-learning" }
      }
    ],
    "totalCourses": 1,
    "totalPages": 1,
    "isSemantic": true
  }
  ```

#### `GET /api/courses/search/suggestions`

Retrieves up to 5 matching course titles as autocomplete search suggestions.

- **Parameters:**
  - `q` (string): Input search text query (minimum 2 characters).
- **Response:** `["Next.js 15 Foundations", "Practical Machine Learning"]`

---

### 2. Admin Telemetry & Management APIs

#### `GET /api/admin/analytics`

Aggregates platform logs and course popularity indexes for the analytics dashboard (restricted to `Role.ADMIN`).

- **Response Format:**
  ```json
  {
    "totalUsers": 24,
    "totalCourses": 6,
    "totalEnrollments": 42,
    "totalBookmarks": 18,
    "activityCounts": [{ "type": "COURSE_VIEW", "count": 128 }],
    "coursePopularity": [
      { "id": "1", "title": "Next.js 15 Foundations", "enrollmentsCount": 24, "avgRating": "4.8" }
    ],
    "categoryStats": [{ "id": "1", "name": "Web Development", "coursesCount": 3 }]
  }
  ```

#### `POST /api/admin/courses`

Creates a new course module in the catalog database (restricted to `Role.ADMIN` with CSRF origin validations).

- **Request Body:**
  ```json
  {
    "title": "Mobile App Engineering",
    "description": "Learn cross-platform development with Flutter.",
    "level": "BEGINNER",
    "categoryId": "4a123e1f...",
    "price": 49.99,
    "published": true
  }
  ```

---

## 🚀 Deployment & CI/CD Pipelines

### CI/CD Workflow

The continuous integration pipeline is defined in [.github/workflows/ci-cd.yml](file:///.github/workflows/ci-cd.yml) and runs on all pushes or pull requests to `main` / `master` branches:

- **Lint Checks:** Evaluates typescript syntax and style guidelines.
- **Test Executions:** Runs unit, integration, and API tests (`npm run test -w web`).
- **Production Build Compile:** Compiles Next.js workspace bundles.
- **Staging Deployment:** Triggers production releases on successful builds.

### Setting Up Environment Credentials

Create an `apps/web/.env` and `packages/database/.env` containing:

```env
# Clerk Auths
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Database Connections
DATABASE_URL="postgresql://postgres:password@localhost:5432/intellilearn"

# Telemetry Integrations
NEXT_PUBLIC_SENTRY_DSN="https://key@sentry.io/project"
NEXT_PUBLIC_POSTHOG_KEY="phc_token"
```

---

## 🤝 Contributing & Lint Policies

### Local Testing Command Triggers

- **Linter Check:** Run `npm run lint` from the root workspace.
- **Vitest Run:** Run all diagnostic suites using `npm run test -w web`.
- **Prettier Format:** Automatically format files with `npm run format`.

### Git Pre-Commit Rules

We use **Husky** and **Commitlint** to maintain a high-quality codebase:

1. **Pre-commit Hook:** Runs `lint-staged` which formats and lints files before allowing commits.
2. **Commit Message Validation:** Enforces Angular-style conventional commits (e.g. `feat: add course recommendations`, `fix: repair prisma query error`).
