# Research: sources/bpf-next/drivers/iommu/rockchip-iommu.c

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/rockchip-iommu.c`
- Purpose: Rockchip IOMMU driver implementing a two-level 4K-page page table, multi-MMU fanout, fault handling, runtime PM, and IOMMU core integration.
- Important symbols: `struct rk_iommu_domain`, `struct rk_iommu`, hardware ops table `struct rk_iommu_ops`, page-table helpers (`rk_dte_*`, `rk_pte_*`), control paths `rk_iommu_enable/disable`, domain ops `rk_iommu_map/unmap/iova_to_phys/attach_device`, and IRQ handler `rk_iommu_irq`.
- Configuration and behavior: supports mapping sizes up to one full page table (`RK_IOMMU_PGSIZE_BITMAP` = 4K..4M); supports two hardware descriptor formats via `iommu_data_ops_v1` and `_v2`, including 32-bit vs 40-bit DMA masks and different address packing.
- Dependencies: Linux DMA APIs, runtime PM, clocks, OF match data, `iommu-pages.h`; driver-private `rk_ops` determines descriptor encoding and allocation flags globally.
- Integration role: each domain owns a shared directory table and list of attached hardware instances; each IOMMU instance can expose multiple register bases and IRQs and mirrors TLB shootdowns across all active MMUs in the domain.
- Risks: `rk_ops` is a global singleton chosen from the first probed compatible and later validated with `WARN_ON(rk_ops != ops)`, so mixed hardware generations in one system are effectively rejected; `rk_iommu_map()` appears to compute `pte_dma` from the raw DTE value variable `dte_index` instead of the page-table physical address, which is worth close review; many address walks use `phys_to_virt`, assuming direct CPU access to DMA memory.
- Study notes: the driver keeps an explicit identity domain and physically disables paging when detached; TLB invalidation is selective on map/unmap and limited to powered-on MMUs only.
