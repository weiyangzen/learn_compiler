# Research: sources/bpf-next/include/linux/soc/ti/ti_sci_inta_msi.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ti/ti_sci_inta_msi.h`
- Purpose: helper API for creating and allocating TI SCI INTA-backed MSI domains.
- Important symbols: `ti_sci_inta_msi_create_irq_domain()` and `ti_sci_inta_msi_domain_alloc_irqs()`.
- Dependencies/integration: ties together fwnodes, MSI domain info, parent irqdomains, TI SCI resources, and device allocation.
- Risks/study notes: this is narrowly scoped IRQ-domain plumbing; no fallback stubs imply direct dependency for callers.
