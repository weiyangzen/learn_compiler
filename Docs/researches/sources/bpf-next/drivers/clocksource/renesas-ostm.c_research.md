# Research: sources/bpf-next/drivers/clocksource/renesas-ostm.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/renesas-ostm.c`
- Purpose: Renesas OSTM driver that uses the first discovered channel as free-running clocksource/sched_clock and subsequent channels as interrupt-driven clockevents.
- Important symbols: `ostm_timer_stop()`, `ostm_init_clksrc()`, `ostm_init_sched_clock()`, `ostm_clock_event_next()`, `ostm_set_periodic()`, `ostm_init_clkevt()`, `ostm_init()`.
- Dependencies/configuration: built on the `timer-of` helper layer plus optional reset control. Uses `clocksource_mmio_init(...readl_up)` and a later platform-driver probe path that re-enters the same init logic.
- Integration role: `system_clock` being `NULL` decides whether a probed channel becomes the clocksource or a clockevent. Additional channels get IRQ-backed periodic/oneshot event devices.
- Risks: singleton `system_clock` makes first-probe order semantically important; the driver calls `ostm_init()` from both `TIMER_OF_DECLARE` and a builtin platform driver, so understanding population flags matters.
- Study notes: `OSTM_CTL` uses the same value for oneshot and freerun (`0x02`) in this file, but usage differs by whether `CMP` is zero/free-run or programmed for events.
