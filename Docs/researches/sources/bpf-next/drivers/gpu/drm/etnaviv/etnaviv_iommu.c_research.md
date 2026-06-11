# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_iommu.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_iommu.c`
Purpose: implements MMUv1 context allocation and simple single-level page table handling. MMUv1 here is a shared-context design because hardware cannot switch contexts cheaply.
Important symbols/config: `struct etnaviv_iommuv1_context`, `PT_SIZE`, `PT_ENTRIES`, `GPU_MEM_START`, `etnaviv_iommuv1_map/unmap/dump/restore`, `etnaviv_iommuv1_ops`, and `etnaviv_iommuv1_context_alloc`. Mapping is fixed at 4 KiB granularity, and unmap writes the bad-page DMA address.
Integration role: selected by `etnaviv_iommu_global_init()` when the GPU lacks MMUv2 support; `restore()` programs MC page table registers and memory base registers. Risks/study notes: only one shared MMUv1 context is supported, so per-client isolation is limited; contiguous single-entry scatterlists may bypass MMU entirely higher up, which makes memory-base calculations important.
