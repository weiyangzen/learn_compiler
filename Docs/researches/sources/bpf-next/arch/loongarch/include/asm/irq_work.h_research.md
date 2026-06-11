# Research: sources/bpf-next/arch/loongarch/include/asm/irq_work.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/irq_work.h`
Single helper for deciding whether irq_work can use a self-interrupt. It returns true only on SMP with `LOONGARCH_CPU_CSRIPI` support. Integration is generic irq_work wakeup policy.
