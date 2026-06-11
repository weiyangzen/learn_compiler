# Research: sources/bpf-next/drivers/clocksource/timer-atmel-pit.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/timer-atmel-pit.c`
- Purpose: AT91 PIT driver combining a periodic clockevent with a synthetic clocksource built from the PIT interval counter and current interval value.
- Important symbols: `struct pit_data`, `read_pit_clk()`, `pit_clkevt_set_periodic()`, `at91sam926x_pit_reset()`, `at91sam926x_pit_interrupt()`, `at91sam926x_pit_dt_init()`.
- Dependencies/configuration: OF MMIO/IRQ/clock, PIT master clock divided by 16, and a shared IRQ handler. No oneshot support is exposed here.
- Integration role: init computes `cycle = pit_rate / HZ`, resets and starts the PIT, registers a composite clocksource whose width depends on `PICNT` plus `ilog2(cycle)`, then installs a periodic clockevent on the same hardware.
- Risks: clocksource quality depends on interrupt-driven accumulation in `data->cnt`; without clockevent interrupts, effective width is limited. The IRQ is shared and the handler explicitly checks that periodic mode is active.
- Study notes: `PIIR` is used for non-destructive clocksource reads, `PIVR` is used in the IRQ path to acknowledge elapsed intervals. Suspend/resume stop and then fully reset the PIT.
