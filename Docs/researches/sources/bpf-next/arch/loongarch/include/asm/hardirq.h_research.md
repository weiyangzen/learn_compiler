# Research: sources/bpf-next/arch/loongarch/include/asm/hardirq.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/hardirq.h`
Defines per-CPU IRQ statistics state and IPI message types. `irq_cpustat_t` holds IRQ numbers, softirq pending bits, and an aligned `atomic_t message`; `NR_IPI` and `enum ipi_msg_type` describe the inter-CPU message set. Integration is low-level IRQ accounting and SMP IPI handling.
