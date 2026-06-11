# Research: sources/bpf-next/drivers/irqchip/irq-gic-its-msi-parent.h

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-its-msi-parent.h`
- Purpose: exports the two ITS MSI parent-op descriptors.
- Integration role: allows GIC ITS implementation files to reference standardized v3/v5 MSI parent behavior without duplicating logic.
- Study notes: intentionally minimal API surface.
