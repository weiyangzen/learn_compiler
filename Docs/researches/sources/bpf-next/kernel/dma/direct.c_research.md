# Research: sources/bpf-next/kernel/dma/direct.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma/direct.c`
- Purpose: core “direct DMA” backend for devices that map RAM without an IOMMU.
- Important symbols/configuration: `zone_dma_limit` defines default low-DMA reachability; `dma_direct_alloc()` / `dma_direct_free()` implement coherent allocations with SWIOTLB, CMA, global coherent pools, uncached remapping, and memory-encryption handling; `dma_direct_map_sg()` / `dma_direct_unmap_sg()` cover SG mapping including PCI P2PDMA; `dma_direct_supported()`, `dma_direct_all_ram_mapped()`, and `dma_direct_set_offset()` are capability/topology helpers.
- Dependencies/integration: deep coupling to SWIOTLB, CMA, arch cache-maintenance hooks, memory encryption, vmalloc/remap helpers, PCI P2PDMA, DMA masks, and device DMA range maps.
- Risks/study notes: behavior is highly config- and arch-dependent; several paths intentionally fall back between CMA, buddy, pools, and bounce buffers; encryption/remap failure paths deserve careful tracing because some failures leak memory rather than risk re-encryption corruption.
