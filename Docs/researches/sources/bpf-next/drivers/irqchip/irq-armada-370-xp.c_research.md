# Research: sources/bpf-next/drivers/irqchip/irq-armada-370-xp.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-armada-370-xp.c`
- Purpose: interrupt controller driver for Marvell Armada 370/XP-family MPIC, including global/per-CPU IRQs, optional IPIs, cascaded mode, suspend/resume, and PCI MSI domains.
- Important symbols: `struct mpic`, `mpic_irq_map()`, `mpic_handle_irq()`, `mpic_handle_cascade_irq()`, MSI helpers (`mpic_msi_*`), IPI helpers (`mpic_ipi_*`), `mpic_of_init()`.
- Dependencies/integration: uses ARM exception entry for top-level mode, chained parent IRQ for cascaded mode, MSI parent domains, SMP affinity/cpuhp, syscore suspend hooks, and DT resource/IRQ parsing.
- Behavior notes: global interrupts are masked/unmasked at controller-global level while per-CPU interrupts use per-CPU mask registers; IPI availability is inferred from absence of a parent IRQ; non-IPI platforms only expose the first 29 per-CPU interrupts in this implementation.
- Risks/study notes: controller semantics are subtle because enablement is split across global and per-CPU registers; MSI/IPI doorbells share resources and resume state; probe truncates supported IRQ count on cascaded platforms.
