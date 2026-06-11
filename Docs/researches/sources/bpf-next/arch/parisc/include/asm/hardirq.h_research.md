# Research: sources/bpf-next/arch/parisc/include/asm/hardirq.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/hardirq.h`
Defines per-CPU IRQ statistics (`irq_cpustat_t`) and helper macros like `inc_irq_stat()`. It integrates with IRQ accounting and debug/proc reporting; note the SMP-only fields and cacheline alignment.
