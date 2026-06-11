# Research: sources/bpf-next/drivers/clocksource/timer-cs5535.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-cs5535.c`
- Purpose: AMD Geode CS5535/CS5536 MFGPT clockevent-only driver using one MFGPT timer fed from the 32.768 kHz source.
- Important symbols: `disable_timer()`, `start_timer()`, `mfgpt_set_periodic()`, `mfgpt_next_event()`, `mfgpt_tick()`, `cs5535_mfgpt_init()`.
- Dependencies/configuration: module-based init, CS5535 MFGPT allocation/setup helpers, optional module parameter for IRQ selection, and a fixed divisor/scale choice (`MFGPT_DIVISOR 16`, `MFGPT_HZ 2048`).
- Integration role: allocates any working-domain MFGPT, binds CMP2 to an IRQ, requests that IRQ, programs scale/event mode, and registers a periodic/oneshot clockevent.
- Risks: no clocksource role; the interrupt handler manually checks setup bits to filter shared IRQs. Timing range and resolution are constrained by the chosen fixed 32 kHz source and divisor.
- Study notes: periodic mode is implemented by leaving CMP2 enabled after clearing the event, while oneshot mode restarts per request. Maximum programmable interval is effectively 16-bit.
