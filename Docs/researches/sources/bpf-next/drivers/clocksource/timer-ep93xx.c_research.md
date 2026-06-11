# Research: sources/bpf-next/drivers/clocksource/timer-ep93xx.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-ep93xx.c`
- Purpose: EP93xx timer driver using 40-bit timer 4 as clocksource/sched_clock and 32-bit timer 3 as a one-shot clockevent.
- Important symbols: `struct ep93xx_tcu`, `ep93xx_clocksource_read()`, `ep93xx_clkevt_set_next_event()`, `ep93xx_clkevt_shutdown()`, `ep93xx_timer_interrupt()`, `ep93xx_timer_of_init()`.
- Dependencies/configuration: OF MMIO + IRQ, `lo_hi_readq()` style access to the 40-bit free-running timer, and `clocksource_mmio_init()` with a custom read callback.
- Integration role: init maps the block, enables timer-4 high-word latching, registers the 40-bit clocksource and sched_clock, then requests the timer-3 IRQ and registers a one-shot clockevent at `EP93XX_TIMER123_RATE`.
- Risks: clockevent name is `"timer1"` even though the code uses timer 3; correctness depends on timer-4 high-byte capture semantics. No periodic mode is implemented.
- Study notes: timer 3 is programmed by clearing control, writing the next load, and re-enabling in periodic-mode bit configuration. Clocksource rate constants are hard-coded in the file.
