# Research: sources/bpf-next/arch/mips/kernel/csrc-bcm1480.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/csrc-bcm1480.c`
- Purpose: BCM1480 clocksource using the ZBbus cycle counter.
- Important symbols: `bcm1480_hpt_read`, `bcm1480_clocksource`, `sb1480_read_sched_clock`, `sb1480_clocksource_init`.
- Dependencies/integration: derives frequency from system PLL config registers and registers both clocksource and `sched_clock`.
- Risks/study notes: frequency computation is platform-specific and inferred from PLL divider bits; if those semantics change, timekeeping breaks.
