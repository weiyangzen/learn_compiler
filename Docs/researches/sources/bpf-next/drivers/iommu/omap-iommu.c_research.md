# Research: sources/bpf-next/drivers/iommu/omap-iommu.c

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/omap-iommu.c`
- Purpose: full OMAP IOMMU driver implementation covering HW enable/disable, TLB programming, software page-table management, runtime PM, fault handling, domain attach/map/unmap, DT probe, and IOMMU core registration.
- Important symbols: `omap_iommu_probe/remove`, `omap_iommu_attach/detach`, `omap_iommu_map/unmap`, `omap_iommu_iova_to_phys`, `omap_iopgtable_store_entry`, `iopgtable_clear_entry[_all]`, `load_iotlb_entry`, `flush_iotlb_page/all`, `omap_iommu_runtime_suspend/resume`, `omap_iommu_domain_activate/deactivate`.
- Configuration and behavior: supports 4K/64K/1M/16M page sizes via `OMAP_IOMMU_PGSIZES`; optional `PREFETCH_IOTLB` path preloads TLB entries; DT properties include `ti,#tlb-entries`, `ti,iommu-bus-err-back`, and DRA7 DSP-only `ti,syscon-mmuconfig`; runtime PM is the real hardware on/off boundary.
- Dependencies: relies on `omap-iommu.h` register helpers and data structures, `omap-iopgtable.h` descriptor/page-table macros, Linux IOMMU core, DMA mapping APIs, OF/platform plumbing, regmap/syscon, and optional platform callbacks from `iommu_platform_data`.
- Integration role: bridges generic `iommu_ops` to mirrored programming of one or more OMAP MMUs attached to a client device; allocates one L1 page table per attached IOMMU instance and keeps all attached MMUs programmed identically.
- Risks: `omap_iommu_attach()` maps the L1 table before `iommu_enable()` and does not unmap on the error path; `omap_iommu_iova_to_phys()` dereferences `omap_domain->iommus` without guarding empty/unattached state; several flows assume DMA and physical addresses are identical for page tables; locking and PM interplay is subtle because TLB flushes can happen around page-table locks.
- Study notes: the fault path first asks the generic fault handler (`report_iommu_fault`) and only logs raw PGD/PTE state if the fault was not handled; attach/detach order is intentionally reversed on teardown to respect potential multi-IOMMU hardware dependencies.
