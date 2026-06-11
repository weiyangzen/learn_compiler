# Research: sources/bpf-next/drivers/irqchip/spear-shirq.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/spear-shirq.c`
Purpose: shared-IRQ demultiplexer for several SPEAr SoC variants, each splitting one masked status register into multiple child IRQ blocks. Important symbols are `struct spear_shirq`, the variant-specific block tables for spear300/310/320, `shirq_handler()` which shifts/masks pending bits, and `shirq_init()` which allocates legacy descriptors plus an `irq_domain_create_legacy()` mapping. Dependencies are DT MMIO and parent IRQs, a global raw spinlock for mask updates, and fixed per-SoC block layouts compiled into the driver. Integration role: each block gets a contiguous virq range and, if it has a chip, a chained parent handler plus simple child IRQ handlers. Risks/study notes: some blocks intentionally use `dummy_irq_chip`, meaning they are accounted for but not locally maskable; this driver still relies on legacy descriptor allocation instead of a pure hierarchical domain.
