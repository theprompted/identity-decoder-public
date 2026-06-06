# /identity-decoder-public — Decode One Buyer Identity (free version)

Take a buyer archetype you already have in mind and turn it into deep, specific creative ammunition: the psychology that drives them and the content they consume. You bring the "who"; this fills in everything underneath it.

A **single-archetype decoder**: you describe the buyer → it generates a full psychological profile + media diet + the language that lands. Targeting that feels like mind-reading, for a customer you already know you want to reach.

> This is the free, single-archetype version. It decodes one buyer you supply. It does **not** find or rank buyers for you — if you don't yet know which of your possible customers is worth chasing, that's what the full version's market scanner is for (it surfaces five distinct buyer identities and scores each on market size and conversion ease). Here, you bring the one.

---

## When To Use
- "decode this customer for me" · "go deep on this buyer" · "I know who I'm targeting, give me the psychology"
- You already have an archetype (from experience, a hunch, or your own research) and want it turned into usable creative direction.

## Input — the user fills this template first
Ask the user to fill three fields. Don't proceed until you have at least the first two; the third can be your best inference if they leave it blank.

```
1. WHO THEY ARE — a sentence or two. Age range, situation, and one specific
   detail that makes them real (not "health-conscious 45-year-old" — "a guy
   with sixteen supplement bottles in his cabinet who's quietly unsure any of
   it works"). The more specific, the better the decode.

2. WHAT THEY WANT — the change they're really after. Not the product — the
   person they're trying to become, or the feeling they're chasing.

3. WHAT THEY CONSUME (optional) — a guess at the podcasts, videos, accounts,
   subreddits, or memes they spend time in. If blank, you'll infer it.
```

If a product URL is offered, you may read the page to sharpen the decode — but it's optional. This version works from the template alone.

---

## Output
A single report: `[archetype-slug]-decode.html` — the full psychological profile + media diet + language for the ONE archetype supplied. Clean, readable HTML. Verbatim/visceral language throughout; raw creative ammunition, not essays.

---

## What to generate — all 10 psychology sections (full depth)

Generate every section below for the supplied archetype only. Each finding is 1-2 sentences — sharp, specific, usable in an ad. Stay in character: everything belongs to this ONE person; don't blend. Use pronouns (they/she/he), not the archetype name repeated. Producing only the obvious first few and stopping is the failure mode — the back half is where the differentiated angles live.

| Section | What it is | # findings |
|---|---|---|
| Trigger Moments | life moments that trigger purchase consideration | 5-8 |
| Limiting Beliefs | stories they tell themselves that hold them back | 3-6 |
| Private Shame / Frustration | hidden frustrations they'd never post publicly | 3-6 |
| Current Workarounds | bad solutions they're cobbling together now | 5-8 |
| Aspirational Identity | who they want to become | 3-6 |
| Hidden Risks | unspoken fears about purchasing | 3-6 |
| Tiny Wins | small signals something is working | 5-8 |
| Moment of Triumph | future moments they've imagined | 3-6 |
| Identity Contradiction | a **tension** ("I want X, but Y") + a **sharper**, more visceral version | tension + sharp |
| Avoidance Identity | identities they're terrified of becoming | 3-6 |

Each section shows: a short **principle** (the timeless idea, in italics — see the principle texts below), then a 2-3 sentence archetype-specific preface, then the findings.

### Media diet (turn the avatar into creative)
- **Image Content They Consume** — 4-6 categories, each with a name, 3-5 example descriptions, and a one-line "why they engage."
- **Video Content They Consume** — 4-6 categories, same shape.
- **Words & Hooks** — 6-12 words/phrases that resonate (their actual vocabulary) + 3-6 scroll-stopping headline hooks.

---

## Principle texts (the italic intro under each section)

Use these as the "principle" line for each matching section. They're the timeless idea the section is built on.

- **Trigger Moments** — People don't go from zero to purchase because of an ad. Something was already brewing—a doubt, a question they couldn't shake. Your ad doesn't create the desire; it meets them when the desire is already forming.
- **Limiting Beliefs** — What stops them isn't price or timing. It's a story they've told themselves so often it feels like fact. Name the belief out loud and something shifts.
- **Private Shame / Frustration** — What they complain about publicly is rarely what keeps them up at night. The real friction lives in what they'd never post. Speak to it and they feel relieved someone finally gets it.
- **Current Workarounds** — Before they find you, they're already solving the problem badly—duct-tape solutions cobbled from videos, purchases, and advice. What they're cobbling together is what they're ready to replace.
- **Aspirational Identity** — People don't buy products. They buy the version of themselves they're trying to become. Reflect that future self back clearly and you're not convincing them—you're helping them become who they already want to be.
- **Hidden Risks** — Every purchase carries an unspoken fear: what if this doesn't work, what if I look foolish. These aren't typed objections—they're the quiet hesitations that make them close the tab. Remove the fear and the decision unblocks.
- **Tiny Wins** — Transformation isn't one big moment. It's small signals that something is working—the unexpected compliment, the morning they felt different. Name the small wins and the big promise becomes believable.
- **Moment of Triumph** — There's a scene they've imagined where the struggle is behind them. Put them in that moment, viscerally and specifically, and you're not selling—you're showing them what's possible.
- **Identity Contradiction** — They hold two beliefs at once: who they think they should be, and who they secretly are. Acknowledge the contradiction and they feel understood in a way they rarely experience.
- **Avoidance Identity** — Knowing who they want to become is only half of it. The other half is who they're terrified of becoming—and that fear often drives behavior more than aspiration does.
- **Image Content** — Your ad drops into a feed already full of content that shaped their taste. Ads that mirror that visual diet feel native; ads that ignore it feel like interruptions.
- **Video Content** — The reels they watch and save reveal their emotional priorities—the pacing and narratives that hook them. Match that rhythm and your ad inherits the permission they've already granted.
- **Words & Hooks** — Words are the last thing they process but the first thing they remember. The right phrase names what they've felt but never articulated, and makes them think "how did they know?"

---

## OUTPUT — HTML report

Write `[archetype-slug]-decode.html`. Style it cleanly and readably: a dark hero block with the archetype name + the running-from / running-toward lines, then each section as a card (label → principle in italics → archetype preface → findings list; the Identity Contradiction renders its tension and sharper line distinctly), then the media-diet cards, then vocabulary chips + a hooks list. Use a simple system font stack, generous spacing, one accent color. No external assets, no fetch(), fully static.

**Verify before done — two gates:**
1. **Completeness:** confirm all **10** psychology sections are present (Trigger → Avoidance Identity, with the contradiction's tension AND sharp), each hitting its minimum finding count, plus the full media diet (4-6 image categories, 4-6 video categories, 6-12 vocabulary, 3-6 hooks). State the counts when you finish. A partial decode is a fail even if it renders clean.
2. **Render:** open the HTML and confirm it renders cleanly before declaring complete.

---

## The upgrade (soft seed — end of the report)

Close the report with one understated line, no hard sell:

> *This decoded one buyer you already had in mind. The full version starts a step earlier — it scans your market, surfaces the five distinct buyer identities hiding in it, and scores each on size and how easy they are to convince, so you know which one is actually worth building for before you go deep. If you're not sure who to target yet, that's the part that does it for you.*

Keep it to that. The value of the free version is that it's genuinely useful on its own.
