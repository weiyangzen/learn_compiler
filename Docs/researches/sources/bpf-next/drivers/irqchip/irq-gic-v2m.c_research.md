# Research: sources/bpf-next/drivers/irqchip/irq-gic-v2m.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-v2m.c`
- Purpose: ARM GICv2m MSI/MSI-X support, managing one or more MSI frame windows and exposing them as an MSI parent domain over the main GIC.
- Important symbols: `struct v2m_data` stores MSI frame resource, SPI range, bitmap allocator, and implementation quirks; global `v2m_nodes` list tracks all frames.
- Allocation flow: `gicv2m_irq_domain_alloc()` finds a contiguous free region in any frame bitmap, prepares IOMMU MSI translation, allocates corresponding parent GIC IRQs, and binds them to `gicv2m_irq_chip`, whose MSI message composition may depend on quirks.
- Quirks: `GICV2M_NEEDS_SPI_OFFSET` handles X-Gene and Broadcom NS2 data-field oddities; `GICV2M_GRAVITON_ADDRESS_ONLY` uses address-only encoding for Amazon Graviton and disables multi-MSI support.
- Discovery/integration: supports both DT child nodes (`arm,gic-v2m-frame`) and ACPI MADT generic MSI frames, then creates one MSI parent domain with `msi_create_parent_irq_domain()`.
- Risks/study notes: teardown must unwind global frame state on errors; SPI validity checks are strict; DT/ACPI can override frame `MSI_TYPER`, but Graviton requires explicit override because its register is unusable.
