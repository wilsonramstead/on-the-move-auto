# On The Move Auto Repair LLC — Demo Site

Single-page demo for a real mobile mechanic (comes to the customer's driveway) serving
New Port Richey and West Pasco County, FL. Built demo-first for outreach — currently
`noindex` until the client signs on.

- **Live (after deploy):** https://wilsonramstead.github.io/on-the-move-auto/
- **og:url:** https://wilsonramstead.github.io/on-the-move-auto/

## Business facts (as provided — nothing invented)

- **Name:** On The Move Auto Repair LLC
- **Type:** MOBILE mechanic — comes to the customer's home or workplace (no shop address; the
  driveway *is* the shop). Framed throughout as "we come to you."
- **Location / area:** Based in New Port Richey, FL 34653; serves all of West Pasco County
  (New Port Richey, Port Richey, Trinity, Holiday, Hudson, Elfers, Odessa).
- **Phone / Text:** (727) 900-9706 — `tel:+17279009706` / `sms:+17279009706` (E.164, sms-first
  CTA for a solo operator).
- **Google:** perfect **5.0 stars, 240 reviews** — the headline hook (a flawless average at
  that volume is nearly unheard of).
- **Reviews used (real, from the Google profile):** Jason Criner (brakes & rotors, beat three
  shop quotes), Summer Washam (pads installed wrong by another shop, fixed in an hour), Rob the
  Brit Home Theaters (arrived 30 min early, no money up front, fair charge).
- **Services shown:** mobile diagnostics, brakes & rotors, starters & alternators, pre-purchase
  inspections, driveway repairs, fluids/oil, batteries & charging, second opinions. All framed
  as driveway-doable, with a "if it can't safely be done curbside we'll tell you straight" line.
- **NOT invented:** no hours, no email, no license/insurance claims, no 24/7 claim, no founding
  year, no owner name. (The original build draft called the owner "Jason" — that was corrected;
  Jason Criner is a *reviewer*, not a stated owner. The Why section now uses company framing.)

## Design (distinct from every other site in the registry)

- **Palette (new):** asphalt near-black `#0e1219` + electric blue `#2f6dff` + acid/road-line
  lime `#c6f23c` on steel-grey text. "Fresh-painted road" feel with a lime lane-marker divider —
  distinct from the red/charcoal and cobalt/amber schemes the other auto sites use.
- **Fonts (new pairing):** **Teko** (condensed display headings) + **Gantari** (body/UI) —
  verified the Google Fonts link resolves HTTP 200. Not used by any other site in the registry.
- Sticky header with a fully-visible click-to-call + text button at 390px; long brand name wraps
  (never clipped) at ≤560px. **No fixed mobile call bar.** Company/process framing, no owner
  "shrine" section.
- Self-contained `index.html`: inline CSS + minimal JS, works from `file://` and with JS off.
  IntersectionObserver fade-ins respect `prefers-reduced-motion`. Semantic HTML, alt text, AA
  contrast, focus states, lazy-loaded below-fold images, `overflow-x:clip` + `min-width:0` +
  longhand vertical padding guards.
- `AutoRepair` JSON-LD with the aggregate rating (**5.0 / 240**), absolute og/twitter image
  (`summary_large_image`), and `noindex` + DEMO comment.
- No contact forms — phone/text is the CTA.

## Images (Unsplash — all verified HTTP 200 and globally unique across all sites)

Photos are stock **placeholders** (representative of the work) — swap for the client's real
photos after the sale.

| Role | Unsplash photo ID |
|------|-------------------|
| Hero / og / JSON-LD (mobile mechanic under a vehicle) | `photo-1683295713523-5fc85f5205f3` |
| Services — mobile diagnostics (engine bay) | `photo-1654616111851-5394318e3279` |
| Services — brakes & rotors (rotor, wheel off) | `photo-1656232976683-7b688560e427` |
| Why band (oil / dipstick check) | `photo-1767180906945-bb92ba750118` |
| CTA band background | `photo-1611288875785-f62fb9b044a7` |

> Fix note: the brakes image originally used `photo-1760317890314-e964ffd7e6a6`, which collided
> with `mj-automotive` and `ulmerton-starkey-auto`. Replaced with the globally-unique brake-rotor
> photo above (verified HTTP 200 + absent from all `websites/*/index.html`).

## Domains

- **onthemoveautorepair.com** — **AVAILABLE (EXACT MATCH), ~$11** (RDAP 404, verified). The
  obvious first-choice domain to register on sign-on.
- No existing/owned domain found for the business (mobile-only, Google-profile-driven).

## Deploy

```
cd websites/on-the-move-auto
git init && git add -A && git commit -m "On The Move Auto Repair demo site"
gh repo create wilsonramstead/on-the-move-auto --public --source . --push
gh api -X POST repos/wilsonramstead/on-the-move-auto/pages -f "source[branch]=master" -f "source[path]=/"
```

Live at: https://wilsonramstead.github.io/on-the-move-auto/

Before go-live: remove the `noindex` meta, swap in the client's real photos, and point
onthemoveautorepair.com (or a fresh ~$11 domain) at the site.

---
Website by [Wilson Innovations](https://wilsoninnovations.net)
