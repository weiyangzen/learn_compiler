# Research: sources/bpf-next/include/linux/iova.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iova.h`
- Purpose: IOVA allocator types and helpers for DMA/IOMMU address management.
- Important symbols/config: `struct iova` stores PFN range; `struct iova_domain` manages the rb-tree, cached nodes, granule, start PFN, 32-bit limits, and per-CPU rcaches; helpers convert between PFNs, DMA addresses, offsets, and alignment (`iova_shift`, `iova_mask`, `iova_align`, `iova_dma_addr`, `iova_pfn`).
- Dependencies/integration/risks/study notes: depends on rbtrees and DMA mapping types. Under `CONFIG_IOMMU_IOVA`, allocation/free/cache APIs are available; otherwise most helpers stub to NULL/0/no-op. The important study point is that all sizing/alignment is in units of the domain granule, so bugs usually come from mixing byte sizes and PFN counts incorrectly.
