# Research: sources/bpf-next/drivers/clocksource/timer-digicolor.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-digicolor.c`
- Purpose: Conexant Digicolor timer driver using Timer B as a 32-bit down-counting clocksource/sched_clock and Timer C as the periodic/oneshot clockevent.
- Important symbols: `struct digicolor_timer`, `dc_timer_disable()/enable()`, `digicolor_clkevt_set_periodic()`, `digicolor_clkevt_next_event()`, `digicolor_timer_sched_read()`, `digicolor_timer_init()`.
- Dependencies/configuration: OF MMIO, one clock, and timer-specific IRQ selection by timer index rather than a single IRQ 0. Uses `clocksource_mmio_init(...readl_down)`.
- Integration role: init maps the shared timer/watchdog registers, enables Timer B as a free-running source, registers sched_clock and clocksource, then attaches Timer C as the event timer.
- Risks: shared register block with the watchdog means the mapping is intentionally non-exclusive; fixed timer choices are hard-coded (`Timer A` reserved, `B` source, `C` events).
- Study notes: event programming is direct count-load plus mode select; the IRQ handler simply forwards to the clockevent layer and does not explicitly acknowledge anything in this file.
