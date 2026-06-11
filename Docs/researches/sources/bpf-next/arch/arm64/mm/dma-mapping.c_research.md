# Research: sources/bpf-next/arch/arm64/mm/dma-mapping.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/mm/dma-mapping.c`
Architecture DMA cache maintenance hooks: clean for device, invalidate for CPU on non-`DMA_TO_DEVICE`, prep coherent pages, and setup device DMA coherence/Xen ops. Dependencies are cacheflush helpers, device cache-line size, and Xen DMA setup. Risks are direct `phys_to_virt()` use and the warning when `ARCH_DMA_MINALIGN` undershoots hardware cache writeback granularity.
