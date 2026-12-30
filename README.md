# TextReel
A vertical AI texting-video studio built with Next.js, TypeScript, Tailwind, Supabase and Remotion.

## Current status
The first runnable foundation includes a polished landing page, editable 9:16 chat editor, participant/message controls, background presets and local video upload, browser-local draft saving, optional AI generation API, Supabase schema with RLS and transactional credit spending, and documented rendering/billing integration points. Auth, cloud sync, payments and MP4 worker execution are not live until configured.

## Run locally
Node.js 20.9+ required. Copy `.env.example` to `.env.local`, run `npm install`, then `npm run dev`. Open http://localhost:3000.

## Supabase
Create a project, run `supabase/schema.sql` in SQL Editor, enable email/password Auth, and set the URL and anon key in `.env.local`. The schema protects projects and credit ledger with row-level security. Credit spending is a transactional database function and checks the authenticated user.

## AI
Set `AI_API_KEY`, optionally `AI_BASE_URL` and `AI_MODEL`. The route calls an OpenAI-compatible chat completions API. Without a key, manual editing works normally.

## Video rendering
The repository includes a Remotion composition and a Node render endpoint. It renders H.264 MP4 with Remotion/FFmpeg and deducts a credit using the Supabase transactional RPC after a successful render. The route is disabled by default. Enable it only on a Node host with Chromium/FFmpeg support and sufficient request duration (a dedicated worker is recommended). Uploaded local background clips are preview-only in this first version; the built-in original backgrounds are rendered.

## Billing
Planned tiers: Starter £1 / 95 generations, Creator £5 / 450, Pro £10 / 1,250. Payments are not enabled. Stripe is recommended over Shopify for a software subscription and one-off credit packs. Add verified webhooks and server-side reconciliation before accepting payments. A parent/guardian must help with provider accounts and business/legal steps that require an adult.

## Background footage
Upload your own clips or use footage with a licence permitting commercial use, modification and redistribution. The built-in background presets are original CSS scenes, not third-party downloads.

## Deploy
Vercel is suitable for the Next.js web app. Set environment variables in Vercel and connect Supabase. Run `npm run build`. Use a separate worker for rendering because serverless request limits vary.

## Security before launch
Add rate limits, upload scanning and size limits, secure private storage policies, verified payment webhooks, account recovery, abuse reporting, retention policy and integration tests. Never commit `.env.local` or provider secrets.