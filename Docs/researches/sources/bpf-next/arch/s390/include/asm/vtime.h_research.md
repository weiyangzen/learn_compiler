# Research: sources/bpf-next/arch/s390/include/asm/vtime.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/vtime.h`
Per-CPU virtual-time accounting helpers updating lowcore timers across system, machine-check, and idle transitions. It depends on lowcore, CPU measurement, and idle state; the idle path’s comments show careful adjustment of `steal_timer` and multithreaded cycle accounting.
