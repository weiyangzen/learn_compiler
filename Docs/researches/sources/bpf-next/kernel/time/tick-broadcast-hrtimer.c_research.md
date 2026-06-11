# Research: sources/bpf-next/kernel/time/tick-broadcast-hrtimer.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/tick-broadcast-hrtimer.c`
- Purpose: implements an hrtimer-backed pseudo clock-event device for broadcast tick delivery.
- Important symbols/config: global `bctimer`, `bc_shutdown()`, `bc_set_next()`, `ce_broadcast_hrtimer`, `bc_handler()`, `tick_setup_hrtimer_broadcast()`.
- Dependencies: hrtimer core, clockevents registration, broadcast coordination via `tick-broadcast.c`.
- Integration role: alternative broadcast backend when a real hardware broadcast device is absent or unsuitable; advertises `CLOCK_EVT_FEAT_HRTIMER`.
- Risks: callback migration/cancellation constraints are central. Comments document why `hrtimer_cancel()` cannot be used while holding broadcast locks. `bc->bound_on` is derived from hrtimer base placement and matters for idle decisions.
- Study notes: read together with `tick-broadcast.c`’s `broadcast_needs_cpu()` and oneshot paths to understand why hrtimer-backed broadcast has extra “CPU must stay awake” cases.
