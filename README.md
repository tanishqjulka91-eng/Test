# CoachPro Elite v2 — Coach Management Platform

A complete rebuild of the CoachPro Elite golf-coach management app as a **single,
self-contained `index.html`** — no build step, no server, no external dependencies.
Open the file in any modern browser and it just works.

The original upload (`OKComputer_教练管理平台_v24.zip`) contained only a minified
production bundle (1.3 MB of compiled React wired to a Firebase backend), which
made it impossible to fix or extend. v2 re-implements the platform from scratch
with readable source, better UI/UX, and richer information — in ~130 KB.

## Run it

```bash
# no install needed — just open it
open index.html        # macOS
xdg-open index.html    # Linux
```

Data persists in the browser's localStorage. First launch seeds realistic demo
data (12 students, packages, sessions, payments across the last 8 months);
Settings → *Reset to demo data* restores it at any time.

## What's inside

| Page | What it gives you |
|---|---|
| **Dashboard** | Monthly revenue KPI with delta, active students, sessions, attendance rate, expiring-package alerts, 8-month revenue trend, weekly session chart, today's & upcoming schedule, recent payments |
| **Students** | Searchable/filterable roster with per-student package progress, attendance %, lifetime spend; full profile drawer (contact, packages, sessions, payments, notes) |
| **Sessions** | Book/edit/complete/no-show/cancel; grouped by day with Today / 7-day / month / past filters |
| **Packages** | Usage progress, days-remaining, expiring ≤ 14 days surfaced in the nav badge, one-click extension with optional fee |
| **Attendance** | Per-month, per-student present/no-show/cancelled counts with rate bars |
| **Payments** | Monthly ledger, gross revenue, club commission vs coach earnings, payment methods breakdown |
| **Reports** | Monthly business summary, revenue chart, CSV export (students, sessions, payments, packages), full JSON backup & restore |
| **Settings** | Coach profile, club name, currency, commission %, theme, data management |

## Improvements over v24

- **Readable, editable source** — one HTML file with plain CSS + vanilla JS instead of a minified bundle.
- **Works offline, zero setup** — the old build required Firebase credentials and a network; v2 stores everything locally and offers JSON backup/restore for portability.
- **Better UI/UX** — consistent design system (light *and* dark theme), status pills, progress bars, hover-tooltip charts, keyboard-accessible modals/drawers, responsive layout down to mobile widths.
- **More information surfaced** — attendance rates, commission split, average revenue per student, coaching hours, expiring-package early warnings, per-student lifetime value.
- **Accessible charts** — hand-rolled SVG with a colorblind-validated palette, tooltips, and direct axis labels; no chart library.
- **No external calls** — no CDN fonts/icons (inline SVG icons), no analytics, no tracking.
