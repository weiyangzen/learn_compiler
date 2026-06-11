# Research: sources/bpf-next/drivers/soc/ti/ti_sci_inta_msi.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/ti_sci_inta_msi.c`
- Purpose: small MSI-domain helper layer for TI K3 interrupt aggregator devices using TI-SCI-managed resources.
- Important symbols: `ti_sci_inta_msi_create_irq_domain()`, `ti_sci_inta_msi_domain_alloc_irqs()`, `ti_sci_inta_msi_alloc_descs()`, chip-op updater `ti_sci_inta_msi_update_chip_ops()`.
- Dependencies/integration: wraps generic Linux MSI/irqdomain APIs, requires TI-SCI resource descriptors, and expects the platform device `id` to be set by the consumer before IRQ allocation.
- Risks: allocation uses “all MSI descs” because indices may be sparse; if the consumer forgets to set `pdev->id`, allocation fails early.
- Study notes: compose/write MSI callbacks are intentionally no-ops because the parent domain/hierarchy carries the real interrupt routing.
