# Research: sources/bpf-next/include/linux/dma-map-ops.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-map-ops.h`
Purpose: internal contract for DMA mapping backends (`struct dma_map_ops`) and architecture/helper glue around them.

Important symbols: `struct dma_map_ops`, `get_dma_ops()/set_dma_ops()`, CMA/coherent/global-pool helpers, common allocation/mmap/remap helpers, DMA-contiguous reservation APIs, coherency helpers, kmalloc safety checks, arch hooks for syncing, direct mapping, setup/teardown, and `dma_dummy_ops`. Dependencies cover devices, page tables, slab, CMA, coherent pools, and many architecture config options.

Integration role: architecture code and DMA backends populate these ops to implement the public DMA API seen in `dma-mapping.h`. Risks: this file is dense with config-dependent stubs, so behavior varies heavily by build; the kmalloc bounce heuristics also encode subtle non-coherent DMA safety rules.

Study notes: this is not driver-facing. The main study value is understanding which public DMA APIs eventually dispatch through which ops.
