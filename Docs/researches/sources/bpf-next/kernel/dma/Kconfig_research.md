# Research: sources/bpf-next/kernel/dma/Kconfig

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma/Kconfig`
- Purpose: configuration surface for the generic DMA subsystem.
- Important symbols/configuration: capability toggles (`HAS_DMA`, `DMA_OPS_HELPERS`, `DMA_OPS_BYPASS`, `ARCH_HAS_DMA_*`), bounce/sync features (`SWIOTLB`, `DMA_NEED_SYNC`), allocator paths (`DMA_DIRECT_REMAP`, `DMA_GLOBAL_POOL`, `ARCH_HAS_DMA_ALLOC`), contiguous allocation (`DMA_CMA`, `DMA_NUMA_CMA`, CMA sizing/alignment), safety/debugging (`DMA_API_DEBUG`, `DMA_MAP_BENCHMARK`), and restricted pools.
- Dependencies/integration: this file explains which C objects in `kernel/dma/` even exist and which arch hooks are expected.
- Risks/study notes: several paths are mutually exclusive by dependency rather than code checks; when reading `direct.c`, `coherent.c`, or `contiguous.c`, this file is the authoritative map for why certain branches are compiled in.
