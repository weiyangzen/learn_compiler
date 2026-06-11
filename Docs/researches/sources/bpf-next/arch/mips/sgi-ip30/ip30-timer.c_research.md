# Research: sources/bpf-next/arch/mips/sgi-ip30/ip30-timer.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-timer.c`
- Purpose: HEART-based clocksource plus CP0-compare clockevent setup for IP30.
- Key symbols: `ip30_heart_clocksource`, `ip30_heart_counter_read()`, `ip30_heart_clocksource_init()`, `plat_time_init()`.
- Dependencies/integration: uses the generic MIPS `c0_compare_interrupt` as the per-CPU clockevent and the HEART count register as the 52-bit continuous clocksource/sched_clock.
- Risks/study notes: although `ip30-common.h` defines a HEART timer IRQ, this file uses CP0 compare for events; HEART count is read-only timing infrastructure here.
