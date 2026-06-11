# Research: sources/bpf-next/kernel/dma/coherent.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma/coherent.c`
- Purpose: manage reserved coherent DMA memory pools for devices and, optionally, a global default pool.
- Important symbols: `struct dma_coherent_mem` stores remapped base, PFN/device address base, allocation bitmap, and lock; `dma_declare_coherent_memory()` / `dma_release_coherent_memory()` bind per-device pools; `dma_alloc_from_dev_coherent()`, `dma_release_from_dev_coherent()`, and `dma_mmap_from_dev_coherent()` are the allocation/free/mmap helpers; DT reserved-memory support wires `"shared-dma-pool"` into device setup.
- Dependencies/integration: uses `memremap(..., MEMREMAP_WC)`, bitmap region allocators, `phys_to_dma()`, `remap_pfn_range()`, and `struct device::dma_mem`.
- Risks/study notes: allocation is page-order based and can fragment; only one coherent pool may be attached per device; reserved-memory setup shares one `rmem->priv` pool object across devices and only detaches `dev->dma_mem` on release.
