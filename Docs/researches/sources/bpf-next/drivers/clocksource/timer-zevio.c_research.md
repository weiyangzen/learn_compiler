# Research: sources/bpf-next/drivers/clocksource/timer-zevio.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/clocksource/timer-zevio.c`
- Purpose: Zevio timer driver using timer1 as a one-shot clockevent and timer2 as a free-running 16-bit MMIO clocksource.
- Important symbols: `struct zevio_timer` bundles both timer channels, interrupt block, clock handle, and synthesized device names; `zevio_timer_set_event()` loads timer1 current value and starts countdown-to-match-zero mode.
- Configuration details: timer names are generated from the resource start address and OF node name; timer2 is started in incrementing “forever” mode and registered via `clocksource_mmio_init(..., 16, clocksource_mmio_readw_up)`.
- Dependencies: OF MMIO/IRQ/clock helpers, clockevent/clocksource APIs, `request_irq()`.
- Integration role: boot-time registration via `TIMER_OF_DECLARE(zevio_timer, "lsi,zevio-timer", ...)`.
- Risks: `request_irq()` failure only logs and does not abort clockevent registration; the return value of `clocksource_mmio_init()` is ignored; clockevent setup is conditional on both second MMIO resource and IRQ existing, so partial DT descriptions degrade silently.
- Study notes: this is a split-channel design with separate interrupt and counter register windows, unlike simpler single-block timer drivers.
