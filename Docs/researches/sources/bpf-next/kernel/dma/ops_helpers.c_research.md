# Research: sources/bpf-next/kernel/dma/ops_helpers.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/dma/ops_helpers.c`
- Purpose: shared helper routines for DMA backends that operate on normal direct-mapped pages.
- Important symbols/config: `dma_common_get_sgtable()`, `dma_common_mmap()`, `dma_common_alloc_pages()`, `dma_common_free_pages()`, plus local `dma_common_vaddr_to_page()`.
- Dependencies/integration: converts coherent CPU addresses to `struct page`, builds one-entry `sg_table`, maps to userspace with `dma_pgprot()`/`remap_pfn_range()`, and maps physical pages through either IOMMU or backend `ops->map_phys`.
- Risks/study notes: assumes the allocation is page-backed and linearly representable via `virt_to_page()`/`vmalloc_to_page()`; allocation/free path uses `DMA_ATTR_SKIP_CPU_SYNC`, so callers must understand cache-maintenance expectations; failure after page allocation frees with `dma_free_contiguous()`.
