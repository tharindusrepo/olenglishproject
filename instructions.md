# SYSTEM SPECIFICATION: G.C.E. O/L English Pass-Guarantee Engine

## 1. Executive Summary
**Project Name:** O/L English Exam Survivor
**Target User:** Sri Lankan students scoring <20% in English who need a guaranteed "S" pass (35+ marks).
**Core Logic:** Shift focus from "Learning English" to "Exam Pattern Matching" and "Template Injection."

## 2. Technical Stack
- **Frontend:** Next.js 14 (App Router) + Tailwind CSS (Mobile-First)
- **Backend/DB:** Supabase (Auth, PostgreSQL, Storage)
- **Audio:** Web Speech API (Browser-native Text-to-Speech)
- **AI Logic:** Google Gemini API (Free Tier) for dynamic essay/letter "Panic Button" generation.

## 3. Database Architecture (SQL)
*Run this in the Supabase SQL editor to initialize the system.*

```sql
-- 1. WORD BANK (Sourced from 2016-2020 Evaluation Reports)
create table word_bank (
  id uuid default uuid_generate_v4() primary key,
  word text not null,
  sinhala_meaning text not null,
  category text check (category in ('action', 'instruction', 'object', 'preposition', 'connector')),
  difficulty_level int, -- 0: L0 (Visual), 1: L1 (Basic), 2: L2 (Pattern)
  collocation_target text -- e.g., 'boat' for word 'row'
);

-- 2. STUDENT PROGRESS (Spaced Repetition Logic)
create table student_progress (
  user_id uuid references auth.users not null,
  word_id uuid references word_bank not null,
  mastery_score int default 0, -- 0-5
  next_review timestamp with time zone default now(),
  primary key (user_id, word_id)
);

-- 3. WRITING TEMPLATES (Slot-Filling Engine)
create table writing_templates (
  id uuid default uuid_generate_v4() primary key,
  test_no int, -- 6, 8, 14, 16
  title text not null,
  skeleton text not null, -- "The {org} has organized a {event}..."
  slots jsonb not null -- [{"key": "org", "label": "Who?", "hint": "School Club"}]
);