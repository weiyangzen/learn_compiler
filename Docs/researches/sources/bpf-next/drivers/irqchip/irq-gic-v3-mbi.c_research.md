# Research: sources/bpf-next/drivers/irqchip/irq-gic-v3-mbi.c

Source group: `group-002058-7f1992ad4d19`
Grouped report: `Docs/researches/groups/group-002058-7f1992ad4d19_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-v3-mbi.c`
Purpose: adds MBI support on top of GICv3 by carving out SPI ranges that can be driven like MSI/MBI doorbells through `GICD_SETSPI_NSR` and optionally `GICD_CLRSPI_NSR`.

Important symbols/configuration:
- Range model: `struct mbi_range { spi_start, nr_spis, bm }`, global `mbi_ranges`, `mbi_range_nr`, `mbi_phys_base`.
- Domain logic: `mbi_domain_ops`, `mbi_irq_domain_alloc/free()`, `mbi_irq_gic_domain_alloc()`.
- Message composition: `mbi_compose_msi_msg()` for standard MSI semantics, `mbi_compose_mbi_msg()` for level-capable MBI using both SETSPI and CLRSPI frames.
- Parent MSI policy: `gic_v3_mbi_msi_parent_ops` changes chip ops depending on `bus_token`.

Dependencies/integration:
- Sits hierarchically above the parent GIC domain from `irq-gic-v3.c`.
- OF-only discovery: requires `msi-controller`, parses `mbi-ranges`, and optionally `mbi-alias` to locate the frame.
- Uses IOMMU MSI setup and `irq-msi-lib` helpers to adapt PCI MSI/MSI-X and platform MSI users.

Risks:
- ACPI is explicitly unsupported; callers reaching this path through non-OF fwnodes get `-EINVAL`.
- Range allocation is bitmap-based and region-local; partial failure handling depends on correct rollback with `mbi_free_msi()`.
- `DOMAIN_BUS_DEVICE_MSI` gains level semantics by overriding chip flags and composing two messages; integration bugs here would show up as stuck level interrupts.

Study notes:
- This file is much narrower than ITS: it does not allocate LPIs, only reserves SPI windows and wraps them in MSI-domain plumbing.
- The key distinction is PCI MSI/MSI-X gets only SETSPI, while generic device MSI gets SETSPI+CLRSPI and level capability.
