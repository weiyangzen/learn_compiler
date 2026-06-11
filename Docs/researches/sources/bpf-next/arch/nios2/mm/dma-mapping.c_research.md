# Research: sources/bpf-next/arch/nios2/mm/dma-mapping.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/mm/dma-mapping.c`
Purpose: arch DMA cache maintenance and uncached-address adjustment. Important functions are `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, `arch_dma_prep_coherent()`, and `arch_dma_set_uncached()`, depending on `phys_to_virt` and cacheflush APIs. Integration role: DMA API backend; risk: `arch_dma_set_uncached()` computes `addr |= CONFIG_NIOS2_IO_REGION_BASE` but returns `(void *)ptr`, which looks inconsistent and worth auditing.
