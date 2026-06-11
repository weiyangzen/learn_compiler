# Research: sources/bpf-next/arch/arm/plat-orion/include/plat/time.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/include/plat/time.h`
Purpose: public declarations for Orion timer base registration and timer subsystem initialization.

Important symbols/configuration: `orion_time_set_base()` and `orion_time_init()`.

Dependencies: MMIO timer/bridge base addresses, timer1 clear-mask, IRQ number, and TCLK frequency.

Integration role: machine init code first supplies the timer register base, then initializes clocksource/clockevent integration for the platform.

Risks: split initialization means callers must set `timer_base` before using time functions; there is no visible guard against calling `orion_time_init()` first.

Study notes: the API separation exists because sched_clock/delay code and bridge interrupt setup use different address blocks.
