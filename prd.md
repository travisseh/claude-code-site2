# PRD: PMM Time Savings Calculator

## Overview
An interactive calculator embedded on the Claude Code landing page that lets product marketers and PMs estimate how many hours per week they'd reclaim by using Claude Code. The output should feel personal, concrete, and slightly shocking — "you're losing 11 hours a week to work you could do in 2."

## Why This Matters
Our target buyer (see persona.md) is skeptical that an "AI coding tool" is relevant to her. Abstract claims don't land. But showing her that her specific, named frustrations — waiting on eng for a landing page, manually checking competitor sites, reformatting battle cards — add up to 10-15 wasted hours/week? That's a number she'll screenshot and share with her manager.

The calculator also doubles as a lead qualification signal. Someone who inputs high hours across multiple categories is a strong fit for ClaudeFluent.

## Target User
Series B SaaS PMM, 3-5 years experience. Uses ChatGPT daily but has never touched a coding tool. Cares about pipeline contribution, competitive intel, content velocity, and launch speed. Her impact is bottlenecked by dependencies on eng, web, and design teams.

## Goals
- Make the time cost of her current workflow viscerally concrete
- Connect each input category to a Claude Code use case she saw on the landing page
- Drive conversion to ClaudeFluent signup
- Keep it dead simple — no more than 60 seconds to complete

## Non-Goals
- Calculating dollar savings or ROI in revenue terms (too many assumptions, loses credibility)
- Collecting email before showing results (friction kills conversion at this stage)
- Building a backend — this is fully client-side

---

## Inputs

Five slider inputs, each tied to a job-to-be-done from the persona. Default values should reflect realistic "Strategic Sarah" numbers so the calculator looks populated and relatable even before she touches anything.

### 1. Competitive Research & Monitoring
- **Label:** "Hours per week tracking competitors (sites, launches, pricing, features)"
- **Range:** 0–10 hrs, step 0.5
- **Default:** 3 hrs
- **Why this input:** She spends Monday mornings manually checking competitor websites. This is her most tedious recurring task.

### 2. Content & Sales Enablement Creation
- **Label:** "Hours per week creating battle cards, one-pagers, launch briefs, or sales decks"
- **Range:** 0–15 hrs, step 0.5
- **Default:** 5 hrs
- **Why this input:** Her backlog of deliverables never shrinks. She spends 30% of her time on formatting and assembly instead of strategy.

### 3. Landing Pages & Web Updates
- **Label:** "Hours per week waiting on or coordinating landing page and website changes"
- **Range:** 0–10 hrs, step 0.5
- **Default:** 3 hrs
- **Why this input:** She files tickets for simple copy changes and waits days. This includes the time spent writing the ticket, following up, reviewing, and requesting revisions.

### 4. Internal Tools & Dashboards
- **Label:** "Hours per week on manual analysis you wish was a dashboard (win/loss, pipeline, competitive tracking)"
- **Range:** 0–10 hrs, step 0.5
- **Default:** 2 hrs
- **Why this input:** She can't get eng resources for internal tools. She's doing quarterly analysis in spreadsheets that should be a live dashboard.

### 5. Launch Coordination Overhead
- **Label:** "Hours per week coordinating across teams to ship GTM assets (design, web, dev, copy)"
- **Range:** 0–10 hrs, step 0.5
- **Default:** 2 hrs
- **Why this input:** She owns the launch but depends on four other teams. Much of her "work" is actually Slack messages, standups, and ticket grooming for other teams.

---

## Calculation Logic

Each category has an efficiency multiplier representing the percentage of that time Claude Code eliminates or drastically reduces. These are intentionally conservative to maintain credibility.

| Category | Multiplier | Rationale |
|---|---|---|
| Competitive research | 70% | Automate monitoring, auto-generate comparison pages. Some manual judgment still needed. |
| Content & enablement | 60% | Claude Code builds the deliverable; PMM still owns strategy and review. |
| Landing pages & web | 85% | Near-total elimination of the dependency. Build and ship yourself. |
| Internal tools & dashboards | 75% | Build the dashboard once, update it yourself. Initial build takes time. |
| Launch coordination | 50% | Reduces dependencies but some cross-team coordination is inherent to launches. |

**Formula:**
```
hours_saved = (competitive * 0.70) + (content * 0.60) + (landing_pages * 0.85) + (dashboards * 0.75) + (launch_coord * 0.50)
```

With defaults: (3 * 0.70) + (5 * 0.60) + (3 * 0.85) + (2 * 0.75) + (2 * 0.50) = 2.1 + 3.0 + 2.55 + 1.5 + 1.0 = **10.15 hours/week**

---

## Output Display

### Primary number
Large, animated counter that ticks up as sliders move:
> **You'd save ~10 hours every week.**

### Supporting context
Three secondary stats below the primary number:
- **Per month:** `hours_saved * 4.3` → "That's ~44 hours/month"
- **Per year:** `hours_saved * 50` → "Or ~507 hours/year" (assumes 50 working weeks)
- **Reframe:** "That's like getting a full extra workday back every week" (show this only when hours_saved >= 8)

### Breakdown
A simple bar chart or horizontal bars showing savings per category, ranked by hours saved. Each bar includes:
- Category name
- Hours saved (e.g., "3.0 hrs saved")
- One-line description of what changes (e.g., "Build competitive pages yourself instead of filing tickets")

### CTA below results
> "Want to start saving those hours this week?"
> [Join ClaudeFluent →] button linking to https://claudefluent.com

---

## UX & Design Notes

- **Placement:** New section on the landing page between the "Use Cases" section and the "Let's be real" objections section. It transitions from "here's what you could do" to "here's how much time it actually saves" to "here are your objections answered."
- **Interaction:** Sliders update the output in real time. No submit button. The results animate as sliders move.
- **Mobile:** Stack sliders vertically. Output stays visible (sticky or scrolls into view after last slider).
- **Tone:** Conversational, not clinical. Labels should sound like how she'd describe her own week, not like a form at a doctor's office.
- **Visual style:** Match the existing site — dark purple accents (#7c3aed), light card backgrounds, Inter font. The output number should be large and impossible to miss.
- **No email gate:** Show the full result without requiring any info. The CTA to ClaudeFluent is the conversion point, not this calculator.

---

## Implementation Notes

- Pure HTML/CSS/JS, inline or in a single file. No frameworks, no build step.
- Sliders should use native `<input type="range">` styled to match the site's purple palette.
- Output number should use `requestAnimationFrame` or CSS transitions for smooth counter animation.
- Bar chart can be simple CSS `width` transitions on div elements — no charting library needed.
- Total page weight should stay under 50kb (the whole site is a single HTML file).

---

## Success Metrics
- **Engagement:** >50% of page visitors interact with at least one slider (tracked via simple event listener, no analytics SDK required initially)
- **Conversion:** Measurable lift in ClaudeFluent CTA clicks from visitors who used the calculator vs. those who didn't
- **Shareability:** The output should be screenshot-friendly. PMMs share this kind of thing on LinkedIn.

---

## Future Considerations (Out of Scope for V1)
- "Email me my results" option for lead capture
- Company-size or role selector that adjusts defaults
- Comparison mode: "Your week now vs. your week with Claude Code" side-by-side visual
- Embeddable widget version for LinkedIn articles or partner sites
