# Research: sources/bpf-next/arch/xtensa/kernel/irq.c

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/irq.c`
Purpose: arch IRQ-domain mapping and top-level IRQ dispatch. Key symbols: `do_IRQ`, `xtensa_irq_domain_xlate`, `xtensa_irq_map`, external IRQ numbering helpers, `init_IRQ`, hotplug `migrate_irqs`. Dependencies: OF irqchip init or legacy PIC/MX init, optional SMP IPI init. Integration role: connects Xtensa interrupt type masks to generic IRQ core handlers. Risks/study notes: IRQ type selection is mask-driven; wrong mask/classification changes handler semantics.
