# Research: sources/bpf-next/arch/sparc/kernel/irq.h

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/irq.h`
Purpose: shared interrupt data structures and platform hooks for SPARC IRQ code. Important symbols: `struct irq_bucket`, `irq_map`, `struct sun4m_irq_percpu`, `struct sun4m_irq_global`, feature bits `FEAT_*`, `struct sparc_config`, `irq_alloc()/irq_link()/handler_irq()`. Dependencies: platform device types, CPU-type constants, `pt_regs`. Integration role: defines the common virtual-IRQ metadata used by SPARC32 handlers and the platform-specific timer/IRQ configuration callbacks. Risks/study notes: `irq_bucket` and related arrays are kernel-internal ABI between C and assembly paths.
