---
name: No-More-AIslop
description: >-
  Check a website for the 7 signs of AI slop and fix them so the site reads
  as human-made. Use when the user says "check this site for AI slop",
  "does my website look AI generated", "review my landing page", "make this
  look less AI", or wants a design review against the 7 AI-slop signs.
  Source of the 7 signs: Atharva Deosthale's reel "The 7 signs a website
  is AI slop" (Instagram, 1 Dec 2026).
---

# No-More-AIslop

Reviews one website per run, against the 7 signs of AI slop, and gives
concrete fixes. A site with 3 or more signs reads as AI slop. A site with
zero reads as human-made.

## Input

Ask for whatever is missing before reviewing. Never guess what the site
looks like.

1. The website URL, or screenshots, or the design/code files.
2. What the site is for, in one line (product, audience, goal).
3. Whether the user wants a report only, or fixes applied too.

## The 7 signs

Check every sign, in order. For each one, record: present or absent,
where it appears, and how strong it is.

### 1. Purple gradients

What it looks like: violet-to-indigo gradient hero backgrounds, gradient
text, gradient buttons, the same purple wash everywhere.

Why it reads as slop: it is the default AI palette. Almost every
generated landing page uses it, so visitors recognise it instantly.

Do instead: pick a deliberate palette from the brand or product. One
restrained accent colour, used on purpose. If a gradient is used at all,
make it subtle and low-saturation, a single soft glow, not a full-bleed
purple wash.

### 2. Pill badges slapped on every section

What it looks like: a small rounded pill label above every section
heading, on every section of the page.

Why it reads as slop: real sites use a badge when it carries news, like
"New" or "Beta". A badge on every section carries no information, so it
reads as filler.

Do instead: use a badge only where it adds real information, one or two
on the whole page at most. Let headings and spacing do the sectioning.

### 3. Fake macOS three-dot window bar

What it looks like: a product screenshot wrapped in a fake macOS window,
red-yellow-green dots, often with a fake URL bar, to make it look like a
real app window.

Why it reads as slop: it is dressing, not the product. Visitors have
seen the same fake chrome on a hundred generated sites.

Do instead: show the real product UI in a plain frame, or a real
screenshot with no fake chrome. If window chrome is needed, use the
product's actual UI, not fake OS chrome.

### 4. Generic icons everywhere

What it looks like: rows of near-identical thin line icons standing in
for real content, every feature gets a generic icon (a bolt, a shield,
a chart, a gear).

Why it reads as slop: the icons say nothing the words do not already
say. They are decoration pretending to be content.

Do instead: use icons only where they speed up scanning. Prefer real
screenshots, diagrams, numbers, or short text. If icons are needed,
keep one consistent set and never let an icon carry meaning the words
should carry.

### 5. Card spam and pointless floating animations

What it looks like: grids of identical cards with one-line blurbs, and
elements bobbing or floating for no reason.

Why it reads as slop: the cards repeat the same shape with no real
content inside, and the motion communicates nothing.

Do instead: fewer cards with real, specific content inside each one.
Vary the layout instead of repeating one card grid. Animate only to
communicate something, like a state change or feedback. Respect
prefers-reduced-motion.

### 6. Fading background grid

What it looks like: a faint grid or dot pattern fading out behind the
hero, the default "tech" backdrop.

Why it reads as slop: it is the stock background of generated sites. It
adds texture without adding meaning.

Do instead: let whitespace and layout create structure. If texture is
needed, use something tied to the product, a real screenshot, a diagram,
or a photo, not a generic grid.

### 7. AI copy and over-honest pricing disclaimers under the CTA

What it looks like: vague superlative copy (supercharge, unlock,
seamless, cutting-edge, empower) plus a long hedging paragraph under
the pricing button reassuring the visitor about everything at once.

Why it reads as slop: the words could describe any product, and the
disclaimer wall reads like the site is arguing with itself.

Do instead: write specific claims with numbers and names. Say what the
product does, for whom, and what changes. Under the CTA, one short
factual line at most. Let the product and real proof do the reassuring.

## Scoring

Count the signs present:

- 0 signs: clean. The site reads as human-made.
- 1-2 signs: light touch-up. Fix the signs found.
- 3 or more signs: reads as AI slop. Needs a rework pass, not a polish.

## Output

Deliver a short report, sign by sign:

- For each sign: present or absent, where it appears on the page, and
  the concrete fix.
- The total score and the verdict in one line.
- Rewritten copy for sign 7, where it is hit, in plain words with
  specific claims.

Before delivering, check the report against this list:

- All 7 signs checked, each with a present or absent call.
- Every "present" has a location on the page and a concrete fix.
- The score matches the count of signs present.
- No em dash character anywhere in rewritten copy. Use commas, hyphens,
  colons, or restructure the sentence instead.
- No invented facts about the product. If a fix needs a fact the user
  has not given, say so instead of making one up.
