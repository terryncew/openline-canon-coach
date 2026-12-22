# openline-canon-coach
# Canon · Coach-Maker · Students (Receipts-Native)

**Test a proposed change in agent behavior without letting the proposal change the acceptance rules.**

This early OpenLine experiment uses a small Python coach and a shadow
simulator. The coach proposes bounded parameter changes; the judge accepts
only those that pass the configured thresholds and writes a JSON tuning
record. It changes style parameters, not neural-network weights or live-agent
authority. [Inspect the implementation](coach/coach.py).

- **Canon (law):** global rules that never move (bands, monotonic risk→safety, hysteresis, exception doctrine).
- **Coach-Maker (style):** proposes a small, *legal* adapter per lane (forgiveness, smoothing, reflex order, VKD posture).
- **Students:** any model/agent that runs with that adapter.
- **Receipts:** every run emits a one-screen tuning record (JSON) you can view on GitHub Pages.

**Why:** explore how different styles can operate under the same fixed rules. This simulator does not establish immunity to policy drift or Goodhart's law.

**Live page (after enabling Pages, branch `main`, folder `/docs`):**
`https://<you>.github.io/canon-coach-students/`

**How it runs:** a GitHub Action (`coach-run.yml`) executes the coach, simulates a shadow run, judges by Canon, and commits a **Tuning Receipt**. No servers or Codespaces.

**Law vs. Style:**
- Law is published in `canon/law.json` (also mirrored to `docs/receipts/canon.json`).
- Style lives in `adapters/<lane>/style.json` and is adjusted only if the shadow run produces a green **Tuning Receipt**.

**Mantra:** Shadow → Tuning Receipt → Live. Law global; style local.
