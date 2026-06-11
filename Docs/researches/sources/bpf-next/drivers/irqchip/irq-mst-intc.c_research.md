# Research: sources/bpf-next/drivers/irqchip/irq-mst-intc.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mst-intc.c`
- Purpose: MediaTek/MStar interrupt controller shim over a parent domain, with mask/polarity control and optional EOI register.
- Important symbols: `struct mst_intc_chip_data`, `mst_set_irq()/mst_clear_irq()`, `mst_intc_mask/unmask/eoi`, `mst_irq_chip_set_type()`, PM polarity save/restore, `mst_intc_domain_alloc()`.
- Dependencies/integration: hierarchical OF-only domain, parent-visible IRQs are remapped through `mstar,irqs-map-range`, syscore PM support stores polarity for all registered instances.
- Risks: PM support tracks all instances in a global list; parent trigger is always forced to `IRQ_TYPE_LEVEL_HIGH` even for edge/falling child requests; `no_eoi` DT flag changes semantics at runtime.
- Study notes: hardware latches edge IRQs so parent sees level-high; that explains the forced parent trigger type and local polarity conversion.
