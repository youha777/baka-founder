# Tuda Sjuda — ideas backlog

Ideas from the founder during playtesting. Record first; implement after prioritization.

## 001 — Daily company briefing
- Source: founder feedback, 2026-12-06.
- Status: implemented in v1.5 preview: daily briefing, normal/manual-speed popup, accelerated-speed news archive.
- At the start of a new game day, show a compact update window summarizing what changed over the previous day.
- Include revenue changes, newly gained customers, and noteworthy developments.
- Suggested additions: cash flow, finished projects, changes in demand and competition, significant expenses, and alerts requiring attention. Clearly distinguish revenue from profit and customers from transactions or followers.
- UX proposal: optional daily pop-up at manual/normal speed; at accelerated speed, collect ordinary updates in a notification feed and pause only for critical decisions (or let the player choose). Avoid turning the planner into a clicker again.
- Use the approved dark Studio visual system. Show comparisons only when data exists; avoid misleading metrics.

## 002 — Live intraday simulation and meaningful speed controls
- Status: implemented in v1.5 preview: hourly simulation, 09:00 operating-day boundary, daytime labor, overnight online sales, speed controls. Needs player balancing and browser UX testing.
- Founder prefers an internal clock to automatic day skipping. Example workday: 09:00–18:00; exact hours and pace to be tuned.
- Projects progress, orders arrive, sales occur and notifications appear throughout the simulated day. Pause to change plans and resume at 1×, 2× or 5×; multipliers accelerate the clock, not instant daily settlement.
- Retain the daily briefing (idea 001). Avoid mandatory repeated clicks; stop for critical decisions and allow routine reports to accumulate at high speed.
- Preserve the 120-minute founder work budget until explicitly rebalanced; distinguish simulated business hours from available founder labor. Define overnight handling and distribute revenues and costs without double counting. Keep the approved dark Studio design.

## 003 — Company progression and staged feature unlocks
- Status: implemented in v1.7.1 preview: revenue milestones, staged hiring limits, locked sidebar item with unlock requirement, level-up notification; existing employees grandfathered. Future scaling remains planned.
- Founder wants the team feature to unlock as a next level, after business progress rather than at startup.
- Proposed cumulative revenue milestones: Founder (start), Entrepreneur (€250, unlock one employee), Manager (€1,000, up to three employees), Director (€5,000, up to five employees), Magnate (€25,000, future multi-company expansion).
- Hiring still requires available cash and the existing three-day reserve; revenue milestones do not waive liquidity constraints. Thresholds are provisional and should be tested across all six models. Future mechanics (departments, advanced automation, multi-company management) must remain marked as planned until implemented.
- UX: locked sections show requirement and progress; reaching a new level triggers a celebratory notification. Preserve the Studio design and existing careers.
