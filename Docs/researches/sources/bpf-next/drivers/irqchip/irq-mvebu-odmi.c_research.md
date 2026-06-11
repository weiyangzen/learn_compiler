# Research: sources/bpf-next/drivers/irqchip/irq-mvebu-odmi.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mvebu-odmi.c`
- Purpose: Marvell ODMI MSI parent domain allocating up to 8 interrupts per ODMI frame and translating them into parent GIC SPIs.
- Important symbols: `struct odmi_data`, `odmi_compose_msi_msg()`, `odmi_irq_domain_alloc/free()`, `odmi_msi_parent_ops`, `mvebu_odmi_init()`.
- Dependencies/integration: early OF IRQCHIP init, builds MSI parent domain over an existing parent host, maps each frame resource and SPI base from DT properties.
- Risks: uses global `odmis`, `odmis_bm`, `odmis_count`; allocation/free bookkeeping is per frame slot, and the error path incorrectly clears `odmin` rather than full `hwirq` index in the bitmap.
- Study notes: each hardware frame provides 8 MSI doorbells only; hwirq numbering is flattened as `frame * 8 + slot`.
