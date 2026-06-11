# Research: sources/bpf-next/drivers/clocksource/timer-cadence-ttc.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-cadence-ttc.c`
- Purpose: Cadence TTC driver using timer 1 as clocksource/sched_clock and timer 2 as periodic/oneshot clockevent.
- Important symbols: `struct ttc_timer`, `struct ttc_timer_clocksource`, `struct ttc_timer_clockevent`, `ttc_set_interval()`, `__ttc_clocksource_read()`, `ttc_setup_clocksource()`, `ttc_setup_clockevent()`, `ttc_rate_change_clocksource_cb()`.
- Dependencies/configuration: platform driver for `cdns,ttc`, two adjacent timer sub-blocks in one TTC, separate input clocks chosen via each timer’s clock-source bit, and clk notifiers to handle frequency changes.
- Integration role: first successful platform probe initializes once via static `initialized`. Clocksource setup enables prescaling and starts an incrementing free-run counter; clockevent setup configures interval mode, IRQs, and clockevent registration.
- Risks: clocksource prescaler must track clock-rate changes exactly; notifier code only accepts near power-of-two scaling with small absolute error (`MAX_F_ERR`). Global static `ttc_sched_clock_val_reg` and `initialized` make this singleton-only.
- Study notes: both source and event divide by a fixed `PRESCALE` of 2048 here. The clocksource notifier may rewrite the prescaler before or after a rate change depending on scale-up vs scale-down direction.
