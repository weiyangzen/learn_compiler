# Research: sources/bpf-next/kernel/dma/contiguous.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma/contiguous.c`
- Purpose: generic DMA-facing wrapper around the Contiguous Memory Allocator (CMA), including early reservation, default/NUMA/device areas, and DT-backed CMA pools.
- Important symbols/configuration: parses `cma=`, `numa_cma=`, and `cma_pernuma=` boot params; `dma_contiguous_reserve()` creates the default area; `dev_get_cma_area()`, `dma_alloc_from_contiguous()`, `dma_release_from_contiguous()`, `dma_alloc_contiguous()`, and `dma_free_contiguous()` are the runtime interfaces.
- Dependencies/integration: depends on CMA core APIs (`cma_alloc`, `cma_release`, `cma_declare_contiguous*`), memblock, NUMA, DT reserved memory, and DMA mapping code that wants large physically contiguous backing.
- Risks/study notes: allocation policy is layered and config-sensitive; single-page allocations intentionally bypass shared CMA pools; the file also maintains an area list (`dma_contiguous_areas[]`) used beyond the default-area pointer.
