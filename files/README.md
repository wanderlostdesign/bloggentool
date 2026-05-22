# Parent Question SEO Engine — Backend

Vercel serverless backend for Kinedu's Parent Question SEO Engine. Wires the Framer widget up to:

- **Reddit trend discovery** (compliant, read-only via Reddit's public JSON endpoints)
- **Article generation** powered by Claude (Sonnet 4.6)
- **Image search** (placeholder by default, Unsplash if key provided)
- **AI image prompt generation**
- **Article export** in Markdown, HTML, SEO metadata, JSON-LD

---

## What's in this folder

```
backend/
├── api/
│   ├── _lib.js                    Shared utilities (Anthropic client, CORS, JSON parsing)
│   ├── health.js                  GET /api/health - smoke test
│   ├── discover-questions.js      POST /api/discover-questions
│   ├── generate-article.js        POST /api/generate-article
│   ├── find-images.js             POST /api/find-images
│   ├── generate-image-prompt.js   POST /api/generate-image-prompt
│   └── export-article.js          POST /api/export-article
├── index.html                     The Framer widget (copy of /index.html)
├── package.json
├── vercel.json                    CORS headers
└── .env.example                   Required env vars
```

---

## Deploy in 5 minutes

### 1. Get an Anthropic API key

1. Go to https://console.anthropic.com
2. Sign up (separate from Claude.ai — pay-per-token billing)
3. Add a small amount of credit ($5–10 is plenty to start)
4. Create an API key under **Settings → API Keys**
5. Copy it — it starts with `sk-ant-api03-...`

### 2. Push this folder to GitHub

```bash
cd backend
git init
git add .
git commit -m "Initial commit"
gh repo create kinedu-seo-engine --private --source=. --push
# or push to an existing repo
```

### 3. Deploy to Vercel

**Option A — via Vercel website (easiest):**

1. Go to https://vercel.com/new
2. Import the GitHub repo
3. Framework Preset: **Other** (it's auto-detected as a static + functions project)
4. Add environment variable:
   - `ANTHROPIC_API_KEY` = your key from step 1
   - `UNSPLASH_ACCESS_KEY` = optional, leave blank for now
5. Click **Deploy**

**Option B — via CLI:**

```bash
npm install -g vercel
cd backend
vercel
# Follow prompts, then set env var:
vercel env add ANTHROPIC_API_KEY
vercel --prod
```

You'll get a URL like `https://kinedu-seo-engine.vercel.app`.

### 4. Smoke test

```bash
curl https://your-deployment.vercel.app/api/health
# → { "ok": true, "hasApiKey": true, ... }
```

### 5. Wire the Framer widget to your backend

Open `index.html`, find this block near the top of the `<script>`:

```js
const API_BASE_URL = "https://your-api-url.com";
```

Replace with your Vercel URL:

```js
const API_BASE_URL = "https://kinedu-seo-engine.vercel.app";
```

Also set:

```js
const USE_MOCK_FALLBACK = false;
```

(Optional — keep it `true` if you want the widget to fall back to mock data when the backend is temporarily down.)

Paste the updated HTML into Framer's Embed component. Done.

---

## How the endpoints work

### `POST /api/discover-questions`

**Request:**
```json
{
  "ageRange": "2 years",
  "topicCategory": "Sleep",
  "source": "Reddit parenting communities",
  "timeRange": "Past month",
  "manualQuestion": "optional"
}
```

**What happens:**
1. Picks a relevant set of parenting subreddits for the topic
2. Fetches top post titles for the time range (public Reddit JSON, no auth, no scraping)
3. Sends ONLY titles + engagement counts to Claude as trend signal (no usernames, no bodies)
4. Claude returns 6 original SEO blog topic ideas with keywords and scores

**Response:**
```json
{
  "topics": [ { "title": "...", "parentQuestion": "...", "primaryKeyword": "...", "seoScore": 92, ... } ],
  "meta": { "redditTitlesAnalyzed": 47, "redditErrors": [] }
}
```

### `POST /api/generate-article`

**Request:**
```json
{
  "title": "Why does my toddler suddenly refuse naps?",
  "parentQuestion": "...",
  "primaryKeyword": "toddler refusing naps",
  "secondaryKeywords": ["...", "..."],
  "ageRange": "2 years",
  "topicCategory": "Sleep"
}
```

**What happens:**
Sends a structured prompt to Claude with the Kinedu voice guide baked in. Returns the full article object the widget expects: `seoTitle`, `metaDescription`, `slug`, `keyPoints`, `bodyHtml`, `bodyMarkdown`, `faq`, `internalLinks`, `externalReferences`, `cta`.

### `POST /api/find-images`

Returns 3 images. If `UNSPLASH_ACCESS_KEY` is set, real Unsplash results. Otherwise placeholder Picsum images so the UI is complete.

### `POST /api/generate-image-prompt`

Returns a single tailored image prompt as `{ prompt: "..." }`.

### `POST /api/export-article`

Bundles an article into all publishing formats server-side. (The widget also bundles client-side, so this is optional.)

---

## Compliance notes

- **Reddit:** read-only access via public `.json` endpoints with a descriptive User-Agent. No OAuth scraping, no usernames stored, no post bodies stored. Only titles + aggregate counts pass through to the model as trend signal. Generated articles are original.
- **No PII:** Nothing is persisted — every request is stateless.
- **Rate limits:** Reddit's public endpoint allows roughly 60 req/min per IP. The widget makes 1 request per "Find SEO Topics" click (which fans out to ~4 subreddits), so well within limits for a content team's usage.

---

## Cost estimate

Using `claude-sonnet-4-6` (current pricing as of May 2026):

- Discover questions: ~2,500 tokens in, ~1,500 tokens out → roughly $0.03 per call
- Generate article: ~1,000 tokens in, ~3,500 tokens out → roughly $0.06 per call

Generating 100 articles/month ≈ **~$9/month** in API costs. Vercel's free Hobby tier covers the hosting.

---

## Local development

```bash
cd backend
npm install
vercel dev
# Functions available at http://localhost:3000/api/*
```

Then open `index.html` directly in your browser and set `API_BASE_URL = "http://localhost:3000"`.

---

## Tuning

- **Change model:** edit `MODEL_ID` in `api/_lib.js`. For higher quality use `claude-opus-4-7`; for lower cost use `claude-haiku-4-5-20251001`.
- **Adjust Kinedu voice:** edit `KINEDU_STYLE_GUIDE` in `api/generate-article.js`.
- **Change subreddit mapping:** edit `SUBREDDIT_MAP` in `api/discover-questions.js`.
- **Add real image search:** add `UNSPLASH_ACCESS_KEY` env var (free dev tier at https://unsplash.com/developers).
