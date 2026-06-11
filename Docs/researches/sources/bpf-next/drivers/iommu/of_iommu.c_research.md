# Research: sources/bpf-next/drivers/iommu/of_iommu.c

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/of_iommu.c`
- Purpose: device-tree helper layer that discovers IOMMU relationships from `iommus`, `iommu-map`, and reserved-memory properties, then initializes `iommu_fwspec` and probes the IOMMU core.
- Important symbols: `of_iommu_xlate()` initializes a fwspec and invokes backend `ops->of_xlate`; `of_iommu_configure()` is the exported main entry point; `of_iommu_get_resv_regions()` builds IOVA reservations from `memory-region` plus `iommu-addresses`.
- Configuration flow: non-PCI devices either walk `iommus` or map a passed ID through `iommu-map`; PCI devices iterate DMA aliases via `pci_for_each_dma_alias()`, request ACS, and optionally set `IOMMU_FWSPEC_PCI_RC_ATS` if `ats-supported` is present.
- Reservation logic: `iommu_resv_region_get_type()` classifies a region as `DIRECT` only for exact physical-to-IOVA matches; otherwise it downgrades to `RESERVED`. `of_iommu_get_resv_regions()` tolerates reserved-memory nodes lacking `reg`, treating them as pure IOVA exclusions.
- Dependencies/integration: ties OF, PCI OF helpers, and the generic IOMMU core together; uses the global `iommu_probe_device_lock` to stabilize `dev->iommu`/fwspec mutation.
- Risks: `of_iommu_xlate()` assumes `iommu_ops_from_fwnode()` returns a valid ops pointer before dereferencing `ops->of_xlate`. Error unwinding in `of_iommu_configure()` distinguishes between pre-existing `dev->iommu` and newly created state, so misuse outside normal bus setup is fragile.
- Study notes: this file is framework glue. Backend-specific behavior is entirely delegated to each driver's `of_xlate()` callback.
