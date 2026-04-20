# 🧠 Vettly — AI-Powered Recruitment Platform

> Match meaning, not keywords. Screen smarter, hire faster.

Vettly replaces brittle keyword-based ATS screening with semantic understanding powered by RAG, vector embeddings, and autonomous LangGraph agent workflows — built end-to-end with AI tools.

---

## The Problem

Traditional ATS systems reject a Django developer for a Python role. Recruiters spend 60+ hours per week scanning resumes manually, missing qualified candidates due to phrasing mismatches. Vettly fixes this by matching *meaning*, not surface-level keywords.

---

## Features

- **Semantic Resume Screening** — RAG pipeline ranks candidates by meaning, not keyword presence
- **LangGraph Agent Workflows** — autonomous screening → shortlisting → email outreach → interview scheduling
- **AI Interview Questions** — dynamically generated per JD and candidate profile
- **HR Admin Dashboard** — manage jobs, view pipeline stages, compare candidates
- **Candidate Portal** — clean application flow with personalized AI-drafted status emails
- **Role-Based Access** — Admin / HR / Hiring Manager permission levels

---

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | Next.js, Tailwind CSS |
| Backend | FastAPI, PostgreSQL |
| AI / Agents | LangChain, LangGraph, Claude / GPT-4o |
| Embeddings | `text-embedding-3-large` + Pinecone / pgvector |
| Email | Resend |
| Auth | JWT + NextAuth |

---

## Quick Start

```bash
git clone https://github.com/your-org/vettly.git
cd vettly && cp .env.example .env
pip install -r backend/requirements.txt
cd frontend && npm install && npm run dev
```

Required env vars: `OPENAI_API_KEY`, `PINECONE_API_KEY`, `RESEND_API_KEY`, `DATABASE_URL`

---

## Built With AI

Code generation, resume parsing, embedding, agent orchestration, email drafting, interview question generation, and this README — all AI-assisted.

---

MIT License

