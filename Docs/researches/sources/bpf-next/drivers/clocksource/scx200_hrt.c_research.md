# Research: sources/bpf-next/drivers/clocksource/scx200_hrt.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/scx200_hrt.c`
- Purpose: module clocksource driver for the Geode SCx200 high-resolution timer, intended as a replacement when TSC is unreliable.
- Important symbols: module params `mhz27` and `ppm`, `read_hrt()`, `cs_hrt`, `init_hrt_clocksource()`.
- Dependencies/configuration: uses SCx200 configuration-block I/O ports from `linux/scx200.h`, reserves the timer I/O region, and programs the high-res timer config register directly.
- Integration role: on module init, enables the timer at either 1 MHz or 27 MHz, applies a ppm adjustment to the advertised rate, and registers a 32-bit continuous clocksource.
- Risks: module parameters directly affect declared frequency and therefore timekeeping correctness; no clockevent support or sched_clock support is present here.
- Study notes: the read path is just `inl()` of the timer value; all complexity is in selecting/configuring the oscillator source and correcting the nominal frequency.
