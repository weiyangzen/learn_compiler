# Research: sources/bpf-next/arch/sparc/kernel/iommu-common.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/iommu-common.c`
Purpose: generic bitmap-based DVMA/IOMMU range allocator shared by SPARC IOMMU users. Important symbols: `iommu_tbl_pool_init()`, `iommu_tbl_range_alloc()`, `iommu_tbl_range_free()`, pool/hash setup, `IOMMU_HAS_LARGE_POOL`, `IOMMU_NO_SPAN_BOUND`. Dependencies: `iommu-helper` bitmap allocators, per-CPU hash seed, device DMA segment-boundary helpers. Integration role: partitions the IOMMU table into pools, allocates contiguous entry ranges with optional flush callbacks, and frees ranges back into the bitmap. Risks/study notes: it assumes `nr_pools` is power-of-two friendly for the hash walk; range-allocation retry/flush behavior is performance-sensitive and impacts fragmentation.
