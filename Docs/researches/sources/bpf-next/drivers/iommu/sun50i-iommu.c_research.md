# Research: sources/bpf-next/drivers/iommu/sun50i-iommu.c

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/sun50i-iommu.c`
- Purpose: Allwinner sun50i IOMMU driver with a shared two-level page table, authority-index-based per-page permissions, cache/TLB invalidation, clock/reset sequencing, and interrupt-driven fault reporting.
- Important symbols: `struct sun50i_iommu`, `struct sun50i_iommu_domain`, descriptor helpers (`sun50i_dte_*`, `sun50i_pte_*`), invalidation routines `sun50i_iommu_zap_*`, domain ops `sun50i_iommu_map/unmap/iova_to_phys/attach_device`, hardware power paths `sun50i_iommu_enable/disable`, and IRQ handler `sun50i_iommu_irq`.
- Configuration and behavior: only 4K pages; L1 has 4096 DTEs and L2 tables have 256 PTEs; permissions are encoded through hardware “ACI” domains (`NONE`, `RD`, `WR`, `RD_WR`) rather than plain R/W bits in the PTE.
- Dependencies: DMA mapping APIs, reset/clock frameworks, OF translation with one IOMMU ID argument, and `iommu-pages.h`.
- Integration role: one hardware IOMMU instance can attach to exactly one active domain at a time, but domain refcounting allows multiple attached devices to share that domain state; attach maps the L1 table for DMA and powers the block up.
- Risks: `sun50i_iommu_attach_device()` increments the domain refcount before checking whether the device is already attached, so repeated attach-to-same-domain calls would overcount; detach clears all DTEs and frees all L2 tables, so the domain effectively owns hardware-specific page-table backing rather than purely abstract mappings; map path rejects >32-bit physical addresses unconditionally.
- Study notes: fault handling differentiates invalid-L1/L2 page-table faults from permission faults and reconstructs access direction from the ACI when possible; range invalidation is done by zapping boundary addresses and page-table-walk cache anchors rather than every page in the interval.
