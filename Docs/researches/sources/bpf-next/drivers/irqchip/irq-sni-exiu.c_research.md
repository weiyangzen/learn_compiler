# Research: sources/bpf-next/drivers/irqchip/irq-sni-exiu.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-sni-exiu.c`
Purpose: hierarchical driver for Socionext EXIU, forwarding up to 32 external lines into a parent GIC-like domain while handling local polarity/edge/level latches. Important symbols are `struct exiu_irq_data`, the local register offsets (`EIMASK`, `EIREQCLR`, `EILVL`, `EIEDG`), `exiu_irq_set_type()`, and the domain translate/alloc functions that normalize OF vs ACPI interrupt specifiers. Dependencies are parent-domain callbacks (`irq_chip_*_parent`), `GIC_SPI` DT conventions, and platform/early-init entry points for DT and ACPI. Integration role: it creates a hierarchy domain, exposes EXIU lines as child IRQs, and always programs the parent as `IRQ_TYPE_LEVEL_HIGH` while locally emulating edge/level semantics. Risks/study notes: level interrupts must be cleared on EOI to avoid latch jams; ACPI alloc path adds `spi_base + 32` into the parent fwspec, so base interpretation is easy to get wrong when tracing mappings.
