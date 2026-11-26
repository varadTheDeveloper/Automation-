# Review Card: KISNA Diamond & Gold Jewellery, Jalna

This repository is the review page for **KISNA Diamond & Gold Jewellery, Jalna** (`businesses/kisna-jalna.json`). It opens at the site's root address, and the printed standee is in `print/`.

A QR-code review page for local shops. A customer scans the standee at the counter, taps a star rating, taps what they liked (or didn't), and gets a short draft written from **their own choices**. They edit it, tap **Copy & open Google**, and paste it into the Google review box.

- Works with **no backend and no API key**. Drafts are built in the browser from templates.
- Optional **AI drafting** with Claude when you set `ANTHROPIC_API_KEY`. The AI may only rephrase what the customer picked. Every chip is checked against the business config on the server.
- **English, Hinglish, and Hindi.** Hindi (Devanagari) appears only when AI is on.
- Three themes, matching the three reference styles: `ivory` (light gold), `noir` (dark gold), and `steel` (white, orange, and steel blue).
- Labelled buttons for Save contact (vCard), WhatsApp, Call, Google page, Instagram, Facebook and Website, plus the address, an embedded map and optional story sections.
- Ratings of 3 stars or less also show **Message the owner** on WhatsApp, next to the Google button rather than instead of it.
- **Printable A5 QR standee** at `/qr.html`.
- Built for one shop per deployment. The code also supports several shops (`/?b=<slug>`) if you ever need it.

---

## How the reference sites were built

I downloaded and studied `shreebanarasjewels.vercel.app`, `vashishtha-emporium-ai.vercel.app` and `ashtavinayakcreations-ai.vercel.app`. All three come from the same template. One of them carries a "Powered by Invyrah" credit.

| Piece | What they used |
|---|---|
| Hosting | Vercel, free tier, one project per shop (`<shop>.vercel.app`) |
| Front end | **One hand-written `index.html`**: inline CSS and plain JavaScript, no framework and no build step |
| Fonts | Google Fonts: *Cormorant Garamond* (italic serif headings) and *Jost* (body) |
| Look | CSS variables for the palette, radial-gradient "glow" backgrounds, an SVG `feTurbulence` film-grain overlay, a 3px gradient bar at the top, a glassy card with blur, pill-shaped category chips, a typewriter animation, and a small 3D tilt on desktop |
| Logo | A PNG, sometimes embedded as a base64 data URI. That's why two of the pages weigh 400 KB and 1 MB |
| "AI" review | `GET /api/getReview?cat=<category>&lang=en\|hinglish`, a Vercel serverless function that returns `{"review": "..."}` |
| Copy & post | `navigator.clipboard.writeText(review)` (with a hidden-textarea fallback), then `window.open("https://search.google.com/local/writereview?placeid=<PLACE_ID>")` |
| Extras | vCard download built from a `Blob`, `wa.me/` WhatsApp link, `tel:` link, Instagram and Facebook links, address |

**The "AI" isn't an AI model.** The API responds in about 150 ms, and its output repeats itself. One sample was "*making charge fixed at 5 percent and making charge stayed just 5 percent*". That's a **phrase-bank template** that glues random pieces together on every request:

```
[opener]. [feature A], [feature B] and [feature C]. [staff phrase]. [closer].
"Best decision to shop here. Trusted diamond quality, making charge fixed at 5 percent ... Courteous staff experience. Recommend to family friends."
```

The page loads a ready-made **5-star review before the customer has said anything**. It picks English or Hinglish at random, and it sends people straight to Google to paste it.

### Why this repo works differently

That flow produces reviews that don't come from the customer's experience. Every visitor gets a pre-written 5-star text about features the business chose. That's a problem for anyone who sells or runs it:

- **Google** removes reviews that don't reflect a genuine experience. It can also restrict a listing that solicits them, by pausing new reviews, removing existing ones, or showing a warning banner on the profile.
- **India**: misleading representations to consumers are an unfair trade practice under the Consumer Protection Act, 2019. The BIS standard for online reviews (IS 19000:2022) says reviews must reflect a genuine experience and shouldn't be written for the customer or selectively published.
- **United States**: since 2024 the FTC's rule bans businesses from procuring reviews that misrepresent the reviewer's experience, with civil penalties for each violation.

This version keeps everything that makes those pages convert: the scan, the polished look, the one-tap draft, copy, open Google, and Hinglish. The difference is that **the customer supplies the facts**: their stars, the chips they tap, and their note. The draft only says what they chose. Low ratings get a fair draft too, not a hidden one. Google still asks the customer to pick the stars themselves. As a result, the business can show the page openly, and the reviews hold up.

---

## Project layout

```
index.html              review page (markup and themes)
assets/app.js           page logic: rating, chips, drafting, copy and open Google, vCard
assets/composer.js      template drafts (no AI), also the fallback when AI fails
assets/vendor/qrcode.js QR generator (MIT, Kazuhiko Arase), served locally
api/draft.js            Vercel function: optional Claude drafting with input validation
functions/api/draft.js  the same function for Cloudflare Pages
lib/review-prompt.js    shared drafting logic used by both
businesses/<slug>.json  one file per shop: name, theme, chips, contact, Google place ID
logos/                  shop logo goes here (SVG or PNG); set "logo" in the shop file
qr.html                 printable A5 standee with the QR code
config.js               default business for this deployment
scripts/                local dev server, config checker, new-business generator
```

## Add a client

```bash
npm install
npm run new -- sharma-sweets "Sharma Sweets" ivory     # creates businesses/sharma-sweets.json
# edit the file: tagline, logo, contact, categories and chips, googlePlaceId
npm run check                                            # validates every config
npm run dev                                              # http://localhost:3000/?b=sharma-sweets
```

**Finding the Google Place ID:** search for the business in Google's *Place ID Finder* (developers.google.com/maps/documentation/places/web-service/place-id) and copy the `ChIJ...` value into `googlePlaceId`. Alternatively, put the "Ask for reviews" link from the owner's Google Business Profile into `reviewUrl`.

**Only have a Google search, "searchviewer" or Maps link?** Run:

```bash
npm run placeid -- "<the google link>"
```

It finds the shop's listing id hidden in the link (e.g. `0x3bda596666aaebc5:0x8595eaba852b6238`), converts it to the Place ID (`ChIJ...`), and prints the direct review link `https://search.google.com/local/writereview?placeid=...`. Put the Place ID in `googlePlaceId`. Then open the review link on a phone once and check the shop's name at the top.

**Chips** are short phrases the customer can tap, under 40 characters and without commas. Write them so customers can say both good and bad things (`good` and `bad` lists). Category chips appear when that category is selected. `general` chips always appear.

**Map and story sections (optional):**
```json
"map": { "query": "Shop Name, Area, City", "zoom": 15 },
"sections": [
  { "eyebrow": "About us", "title": "Short headline", "paragraphs": ["First paragraph.", "Second paragraph."] }
]
```
The map is a keyless Google Maps embed with an "Open in Maps" button. Sections appear as cards under it. Only write things the shop has confirmed.

Optional colour overrides: `"colors": { "accent": "#...", "accent2": "#...", "bg": "#...", "bg2": "#...", "ink": "#..." }`.

## Deploy on Vercel

1. Push this repo to GitHub and import it in Vercel. No build command or framework preset is needed.
2. For one deployment per client, set `window.DEFAULT_BUSINESS` in `config.js`. For one shared deployment, give each client `https://<your-app>.vercel.app/?b=<slug>`.
3. Optional AI drafting: in **Settings → Environment Variables**, add `ANTHROPIC_API_KEY`. `CLAUDE_MODEL` is optional and defaults to `claude-opus-5-5`. `claude-haiku-5-5` costs a small fraction as much and is plenty for 25–70-word drafts.
4. Open `/qr.html?b=<slug>` and print the standee on A5.

## Or deploy on Cloudflare Pages

The same repo runs on Cloudflare Pages too. Its free plan allows commercial use and has no bandwidth cap.

1. dash.cloudflare.com → **Workers & Pages → Create → Pages → Connect to Git** → pick this repo.
2. Build settings:
   - Framework preset: **None**
   - Build command: `npm run build:cf`
   - Build output directory: `dist`
3. **Save and Deploy.** You get `<project>.pages.dev`.
4. Optional AI drafting: **Settings → Variables and Secrets** → add `ANTHROPIC_API_KEY` (as a Secret) and optionally `CLAUDE_MODEL`, then redeploy.

`functions/api/draft.js` is the Cloudflare version of `api/draft.js`. Both use the shared logic in `lib/review-prompt.js`. To test locally the way Cloudflare runs it: `npm run build:cf && npx wrangler pages dev dist`.

### AI drafting details

`POST /api/draft` takes `{ slug, rating, category, good[], bad[], note, lang, variant }`.

- Rating, category, and chips are validated against `businesses/<slug>.json`. Unknown chips are dropped, so the endpoint can't be used to generate arbitrary text.
- The customer's note is capped at 400 characters and passed to the model as data, not as instructions.
- Effort is `low`. Server-side refusal fallback is on for the models that support it.
- A best-effort rate limit of 12 requests per minute per IP. For more protection, add a Vercel Firewall rule.
- Any failure (no key, rate limit, or an API error) falls back to the template composer, so the customer always gets a draft.
