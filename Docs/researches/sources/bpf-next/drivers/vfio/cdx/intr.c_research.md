# Research: sources/bpf-next/drivers/vfio/cdx/intr.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/cdx/intr.c`
- Purpose: implements VFIO IRQ programming for CDX devices using MSI and eventfd triggers.
- Important symbols/config: `vfio_cdx_msi_enable/disable`, `vfio_cdx_msi_set_vector_signal`, `vfio_cdx_set_msi_trigger`; handler `vfio_cdx_msihandler()` simply signals the bound eventfd.
- Dependencies/integration: relies on CDX MSI helpers (`cdx_enable_msi`, `msi_domain_alloc_irqs`, `msi_get_virq`) and the `vfio_irq_set` action/flag model. Called from `main.c` via `vfio_cdx_set_irqs_ioctl()`.
- Risks: partial block programming rollback is manual; per-vector teardown must free IRQ, name, and eventfd ref in the right order; trigger-only semantics are supported, other actions are rejected.
- Study notes: the code assumes a single IRQ index representing all MSI vectors, with range programming inside that index.
