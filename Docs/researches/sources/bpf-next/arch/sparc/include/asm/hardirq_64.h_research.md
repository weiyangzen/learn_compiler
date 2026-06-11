# Research: sources/bpf-next/arch/sparc/include/asm/hardirq_64.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/hardirq_64.h`
Purpose: SPARC64 hardirq extensions. Important symbols: `__ARCH_IRQ_STAT`, `local_softirq_pending_ref`, `ack_bad_irq()`. Dependencies: `cpudata.h` and per-CPU layout. Integration role: wires generic IRQ stat code to `__cpu_data.__softirq_pending`. Risks/study notes: depends on the cpudata field staying at the documented location.
