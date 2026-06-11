# Research: sources/bpf-next/kernel/dma/direct.h

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma/direct.h`
- Purpose: inline fast-path helpers and prototypes for the direct DMA backend.
- Important symbols: `dma_direct_map_phys()` is the central addressability/bounce/sync helper; `dma_direct_unmap_phys()` mirrors it; inline single-buffer sync helpers call SWIOTLB and arch cache ops; SG sync/unmap helpers are conditionally declared based on config.
- Dependencies/integration: includes `linux/dma-direct.h`, `linux/memremap.h`, and SWIOTLB/arch DMA hooks indirectly; consumed by direct-DMA callers and the mapping core.
- Study notes: good file to study first if the goal is understanding the semantics of “direct map/unmap” before reading the larger control flow in `direct.c`.
