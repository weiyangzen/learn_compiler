# Research: sources/bpf-next/drivers/iommu/exynos-iommu.c

Source group: `group-002048-eb3061fdec5d`
Grouped report: `Docs/researches/groups/group-002048-eb3061fdec5d_research.md`

## `sources/bpf-next/drivers/iommu/exynos-iommu.c`
- Purpose: Samsung Exynos SYSMMU driver with its own page-table format, versioned hardware abstraction, runtime-PM-aware controller attachment, and explicit page-table/TLB management.
- Important symbols/config: custom PTE/page-size macros, `struct exynos_iommu_owner`, `exynos_iommu_domain`, `sysmmu_drvdata`, `sysmmu_variant`; version-specific fault decoders; control helpers such as `__sysmmu_enable()`, `sysmmu_tlb_invalidate_entry()`, domain ops `exynos_iommu_map()/unmap()/iova_to_phys()`, and OF binding via `exynos_iommu_of_xlate()`.
- Dependencies: generic IOMMU core, DMA sync helpers for page-table memory, runtime PM, multiple clocks, and `iommu_dma_get_resv_regions()` from dma-iommu.
- Integration role: each master can own multiple SYSMMU controllers; attaching a domain pushes the same page-table base into all controllers on the owner list and invalidates their TLBs as mappings change.
- Risks: hardware-version quirks are central, especially SYSMMU v3.x FLPD-cache bugs and v5 36-bit entry encoding; globals `PG_ENT_SHIFT`, `LV1_PROT/LV2_PROT`, and `dma_dev` are initialized from probe order; the IRQ path panics on faults not recovered by `report_iommu_fault()`.
- Study notes: the unusual mechanism is `ZERO_LV2LINK` plus zero level-2 table sharing, then replacing it with real L2 tables while invalidating FLPD/TLB state to avoid speculative cached-fault behavior.
