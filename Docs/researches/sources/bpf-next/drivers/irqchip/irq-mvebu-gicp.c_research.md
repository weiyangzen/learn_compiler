# Research: sources/bpf-next/drivers/irqchip/irq-mvebu-gicp.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mvebu-gicp.c`
- Purpose: Marvell GICP MSI parent domain that allocates from SPI ranges and composes two-message MSI payloads (set/clear).
- Important symbols: `struct mvebu_gicp`, `gicp_idx_to_spi()`, `gicp_compose_msi_msg()`, `gicp_irq_domain_alloc/free()`, `gicp_msi_parent_ops`, `mvebu_gicp_probe()`.
- Dependencies/integration: platform MSI parent stacked over a GIC domain, uses `marvell,spi-ranges` to describe available SPIs, and clears pending interrupts in the hardware window at probe.
- Risks: only one hwirq allocated per request path despite `nr_irqs` parameter; `gicp_compose_msi_msg()` writes a two-entry MSI message array, so callers must support level-MSI style paired messages; bitmap index must be translated through potentially fragmented SPI ranges.
- Study notes: this is a range allocator, not a demuxer; the physical register block itself acts as the MSI doorbell target.
