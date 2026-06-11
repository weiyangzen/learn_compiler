# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_iommu_v2.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_iommu_v2.c`
Purpose: implements MMUv2 context management with master/slave TLBs, optional secure-mode PTA programming, and 4 KiB PTE creation. It supports independent contexts and FE-triggered MMU/PTA reconfiguration.
Important symbols/config: `MMUv2_PTE_*` flags, `MMUv2_MTLB/STLB_*` index macros, `struct etnaviv_iommuv2_context`, `etnaviv_iommuv2_ensure_stlb`, `map/unmap/dump`, `restore_nonsec`, `restore_sec`, `etnaviv_iommuv2_get_mtlb_addr`, `etnaviv_iommuv2_get_pta_id`, and `etnaviv_iommuv2_context_alloc`. `restore_sec()` uses global PTA memory and secure MMU registers; non-secure restore builds FE commands to configure MMUv2.
Integration role: this is the MMU backend used when `chipMinorFeatures1_MMU_VERSION` is set; submit softpin support also depends on MMUv2. Risks/study notes: secure vs non-secure restore paths diverge materially; `etnaviv_iommuv2_free()` must clear PTA allocation bits; `unmap()` assumes the STLB already exists, so callers rely on valid prior map state.
