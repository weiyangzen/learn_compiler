# Research: sources/bpf-next/arch/arm/xen/mm.c

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/xen/mm.c`
- Provides Xen-aware DMA cache maintenance and SWIOTLB decisions for ARM guests, including page-by-page `GNTTABOP_cache_flush` hypercalls and late SWIOTLB init when Xen requires it.
- Important symbols are `xen_dma_sync_for_cpu`, `xen_dma_sync_for_device`, `xen_arch_need_swiotlb`, and `xen_mm_init`. Dependencies include Xen grant-table ops, DMA mapping helpers, and SWIOTLB; main risks are cache-coherency correctness, especially when foreign pages or non-coherent devices are involved.
