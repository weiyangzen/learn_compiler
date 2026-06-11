# Research: sources/bpf-next/arch/x86/include/asm/timer.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/timer.h`
- Scheduler-clock and cycle-to-ns conversion declarations. Defines `native_sched_clock()`, paravirt sched clock override, and `struct cyc2ns_data`.
- Integration is timekeeping fast paths and CPU frequency recalibration. Risk: `cyc2ns_data` continuity comment matters; dynamic frequency changes depend on offset+multiplicative form, not a simple scale.
