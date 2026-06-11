# Research: sources/bpf-next/drivers/clocksource/timer-davinci.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-davinci.c`
- Purpose: TI DaVinci timer backend using TIM34 as a periodic clocksource and TIM12 as a one-shot clockevent, with a special single-half mode when TIM34 is reserved.
- Important symbols: `struct davinci_clockevent`, `davinci_clocksource`, `davinci_clockevent_set_next_event_std()`, `davinci_clockevent_set_next_event_cmp()`, `davinci_clocksource_init_tim34()`, `davinci_clocksource_init_tim12()`, `davinci_timer_register()`.
- Dependencies/configuration: external `struct davinci_timer_cfg` from `clocksource/timer-davinci.h`, a prepared functional clock, reserved memory region, IRQ resources, and optional compare-register support via `cmp_off`.
- Integration role: `davinci_timer_register()` is the main entry point; it maps the block, resets it, creates one clockevent device on TIM12, sets up a 32-bit clocksource/sched_clock on TIM34 or TIM12, and registers the IRQ-backed event source.
- Risks: behavior depends on whether `cmp_off` is nonzero; in compare mode TIM12 doubles as both clockevent and clocksource, otherwise TIM12/TIM34 are split. Resource ownership is manual (`request_mem_region`, `ioremap`, `request_irq`).
- Study notes: TIM12 standard mode programs `PRD12` and oneshot enable, while compare mode writes an absolute future compare value relative to current TIM12. The clocksource always uses a 32-bit register and exposes `CLOCKSOURCE_MASK(32)`.
