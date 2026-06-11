# Research: sources/bpf-next/drivers/clocksource/timer-ti-32k.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/clocksource/timer-ti-32k.c`
- Purpose: minimal OMAP/TI 32 KHz counter driver registering a persistent clocksource and `sched_clock`.
- Important symbols: global `ti_32k_timer` contains MMIO base, chosen counter register, and clocksource descriptor; `ti_32k_timer_init()` selects legacy vs “highlander” counter offset using revision scheme bits.
- Configuration details: `CLOCK_SOURCE_SUSPEND_NONSTOP` is added on all machines except `"ti,am43"`; `ti_32k_timer_module_init()` conditionally enables parent `fck`/`ick` clocks and clears a `ti,sysc` control register to force active idle behavior.
- Dependencies: OF MMIO/clock helpers, `clocksource_register_hz()`, `sched_clock_register()`.
- Integration role: early boot registration via `TIMER_OF_DECLARE(ti_32k_timer, "ti,omap-counter32k", ...)`; other TI timer code checks for this compatible to decide whether a DMTimer clocksource is needed.
- Risks: clock enabling has no paired teardown, which is fine for early boot but means this is not a reusable runtime driver; behavior depends on parent-node compatibility with `"ti,sysc"`.
- Study notes: this file is the canonical “always-on slow clocksource” counterpart to the larger DMTimer system-timer selection logic.
