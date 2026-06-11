# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_mmu.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_mmu.c`
Purpose: higher-level MMU manager shared by v1/v2 backends. It maps GEM scatterlists into GPU VA space, manages eviction/reaping with `drm_mm`, tracks suballocator mappings for cmdbufs, and owns global MMU object lifetime.
Important symbols/config: `etnaviv_context_map/unmap`, `etnaviv_iommu_map`, `etnaviv_iommu_find_iova`, `etnaviv_iommu_insert_exact`, `etnaviv_iommu_map_gem`, `etnaviv_iommu_unmap_gem`, `etnaviv_iommu_get_suballoc_va`, `etnaviv_iommu_context_init`, `etnaviv_iommu_global_init/fini`. Alignment is strictly 4 KiB; soft eviction uses `drm_mm_scan` and only reaps idle mappings with `use == 0`.
Integration role: called from GEM mapping/submission code to obtain IOVAs and from GPU init to create the global MMU state and bad page/PTA allocations. Risks/study notes: mapping reuse and eviction are subtle; `mapping->context` can be cleared by a concurrent reap path, so unmap checks for that; MMUv1 can synthesize suballoc mappings without real PTEs, unlike MMUv2.
