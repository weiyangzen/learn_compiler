# Research: sources/bpf-next/drivers/irqchip/irq-gic-v5-its.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-gic-v5-its.c`
- Purpose: GICv5 ITS driver that turns DeviceID/EventID pairs into LPIs for MSI/MSI-X, with OF and ACPI discovery paths.
- Important symbols: `gicv5_its_chip_data` owns the ITS MMIO base, device xarray, device-table config, and MSI-domain flags; `gicv5_its_dev` tracks one requester’s ITT, event bitmap, DeviceID, and translate-frame address. Core flows are `gicv5_its_device_register()`, `gicv5_its_irq_domain_alloc()/free()/activate()/deactivate()`, and the linear vs 2-level table allocators.
- Dependencies/integration: built on `arm-gic-v5.h`, the parent LPI domain from `gicv5_global_data.lpi_domain`, MSI domain helpers, IOMMU MSI preparation, and ACPI IORT token registration for translate frames. Cache maintenance is explicit via `gicv5_its_dcache_clean()` and invalidation commands.
- Risks/study notes: `gicv5_its_init_bases()` takes `noncoherent` but ignores it and instead consults OF state, which looks wrong for ACPI; it also dereferences `np->full_name` after `to_of_node(handle)` even when the handle may be non-OF. Study the device-table/ITT encoding macros and the invalidate/sync ordering, since correctness depends on exact cache and register sequencing.
