# Research: sources/bpf-next/arch/csky/kernel/irq.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/irq.c`
Very small IRQ init wrapper: `init_IRQ()` calls `irqchip_init()` and then `setup_smp_ipi()` when SMP is enabled. It is the architecture’s IRQ bootstrap point.
