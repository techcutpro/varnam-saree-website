---
name: saree-store-website
description: Build a premium scroll-animated website for any saree / ethnic-wear store (Kanchipuram silk style) from the included VARNAM template - swap brand, products, prices and photos, then test on desktop and mobile.
---

# Saree Store Website (VARNAM template)

The `template/` folder is a finished, working website (VARNAM - Kanchipuram Silks). Never start from scratch: copy `template/` to a new folder and change it for the user's store. It runs offline - open `index.html` in Chrome. Stack: plain HTML/CSS/JS + Three.js, GSAP, Lenis (all in `lib/`), fonts in `fonts/` (Anton, Inter, Playfair Display).

## 1. Ask the user (one short message)
- Store name, city, one-line tagline
- What they sell (Kanchipuram, Banarasi, Paithani, lehenga, kurtis...)
- 6-10 product names with prices (or let you invent realistic ones)
- Their photos (models in sarees, shop, close-up of fabric) - or permission to generate AI photos
- Phone / WhatsApp / address for the footer

## 2. What to change in `index.html`
All content lives in JS arrays near the top of the main `<script>`. Edit them; the page builds itself from them.

| Array | Section on the page | Format |
|---|---|---|
| `MOODS` | "Six Moods" arches | `[title, subtitle, imageName]` |
| `LOOKS` | "Try the Look" (model + outfit list with prices) | `[lookName, modelImage, [item, price]...]` |
| `SILKS` | "Pick a Silk" colour card fan | `[name, cardColour, image, price]` |
| `RACK` | "Every silk, on the rail" | `[name, price]` (fabric strip comes from `img/rack.webp`) |
| `MUSE` | "Draped in devotion" gallery | `[name, price, image]` |
| `REELS` | "Silk, in motion" reel cards | `[title, place, image, duration]` |
| `BRIDE` | "The Bridal Edit" | `[name, price, image, discountText]` |
| `WEAVES` | "Three silks" 3D weave section | `[name, price, mrp, colour]` |
| `MNAMES` | model names in the look picker | names for `m1`...`m8` |
| `tk` | scrolling ticker text | one string |

Also change: `<title>`, the brand word in the hero `<h1>`, nav brand, footer text, phone/address. Search the file for `VARNAM` and replace every one.

## 3. Images (`img/` folder)
Keep the same file names so nothing breaks - just replace the files:
- `hero2.jpg` hero banner, `showroom.jpg` store interior, `silk.jpg` fabric close-up
- `m1.webp`...`m8.webp` model photos (portrait, plain light background works best, ~900x1300)
- `p1.jpg`...`p6.jpg`, `l1.jpg`...`l6.jpg`, `bride.jpg` lifestyle and bridal photos
- `rack.webp` a long strip of sarees hanging side by side

AI photos: one image per prompt, realistic Indian model, natural light, "shot on a full-frame camera", no text in the image. Remove white backgrounds where a cut-out is needed.

## 4. Check before handing over
- Open on desktop width (1280+) and phone width (390): scroll the whole page, nothing should overlap or cut off, prices readable.
- Smooth scroll must not stutter; if a section lags, use `.webp` images under ~300 KB.
- Hand over the whole folder (or a zip). It can be hosted free on Netlify / Vercel / GitHub Pages by uploading the folder as-is.

## Rules
- Keep the motion subtle and premium: no bouncy animations, no extra pop-ups.
- Use only the user's real names, prices and contact details in the final site.
- Don't delete the `lib/` or `fonts/` folders - the site needs them.
