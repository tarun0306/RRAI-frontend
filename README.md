# RRAI Customer Portal

The citizen-facing emergency intake portal for **RRAI (Royalty Rescue AI)**. People report an emergency through a short, validated form and get a reference number back. The API lives in [RRAI-ENGINE](https://github.com/tarun0306/RRAI-ENGINE).

![Next.js](https://img.shields.io/badge/Next.js_14-000000?logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)

## Features

- **Emergency intake form** (`components/EmergencyIntakeForm.tsx`) built with React Hook Form and Zod: caller details, location and LGA, emergency type, complaint, people affected, preferred language, and required consent.
- **Confirmation screen** showing the incident reference number after submission.
- **Fallback banner** listing emergency phone numbers so people always have another way to get help.
- **Translatable text** with `next-intl` (`messages/en.json`).
- **Accessible UI components** from shadcn/ui on Radix primitives.
- **Development API stub** at `app/api/incidents/route.ts` that validates the request and returns a synthetic response, so the UI works without the backend.

## Run locally

```bash
npm install
cp .env.local.example .env.local   # optional
npm run dev
```

Open http://localhost:3000.

Leave `NEXT_PUBLIC_API_URL` empty to use the built-in stub, or set it to the RRAI-ENGINE URL (for example http://localhost:8080) to use the real API.

## Tech stack

Next.js 14 (App Router) · React 18 · TypeScript · Tailwind CSS · shadcn/ui · Radix UI · React Hook Form · Zod · next-intl
