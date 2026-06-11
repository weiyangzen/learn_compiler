# Research: sources/bpf-next/drivers/clocksource/mxs_timer.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/mxs_timer.c`
- Purpose: Freescale MXS TIMROT timer driver using one hardware timer for clockevents and another for the clocksource; v1 hardware exposes only 16 bits, v2 exposes 32 bits.
- Important symbols: `timrot_is_v1()`, `timrotv1_get_cycles()`, `timrotv1_set_next_event()`, `timrotv2_set_next_event()`, `mxs_clocksource_init()`, `mxs_clockevent_init()`, `mxs_timer_init()`.
- Dependencies/configuration: OF MMIO/IRQ/clock, STMP reset helpers, `clocksource_mmio_init()` for v2, and version detection from different version-register offsets for MX23 vs MX28.
- Integration role: init resets the block, reads version, programs timer 0 as event source and timer 1 as free-running source, then registers IRQ-backed one-shot clockevents and a continuous clocksource.
- Risks: v1/v2 behavior diverges materially; v1 clocksource width is only 16 bits and uses a custom read function, while v2 also installs `sched_clock`. Error cleanup is minimal after partial init.
- Study notes: both event and source timers are configured as decrementing timers; logical time is produced by bitwise inversion. Timer source selection differs between v1 (`32KHZ_XTAL`) and v2 (`TICK_ALWAYS`).
