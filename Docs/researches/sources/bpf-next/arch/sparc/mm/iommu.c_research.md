# Research: sources/bpf-next/arch/sparc/mm/iommu.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/iommu.c`
SBUS IOMMU DMA backend for sparc32. `sbus_iommu_init()` programs the IOMMU window and page table, builds a colored bitmap allocator, and selects DMA ops based on whether page flushing must be global or per-page; mapping code writes IOPTEs, invalidates IOTLB entries, and optionally flushes CPU cache lines before DMA.

Dependencies include SBUS/IOMMU registers, platform discovery, SRMMU cache behavior, `bit_map_*` allocators, and separate page-flush implementations (`viking_*`, `__flush_page_to_ram`, `flush_page_for_dma`). Important study notes are the page-coloring support for HyperSparc coherence and the split between streaming map/unmap paths and consistent-memory `alloc/free` paths.
