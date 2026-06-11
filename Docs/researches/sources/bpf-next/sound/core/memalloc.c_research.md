# Research: sources/bpf-next/sound/core/memalloc.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/memalloc.c`
- Purpose: generic ALSA DMA/memory allocator framework covering contiguous pages, vmalloc, coherent DMA, noncontiguous DMA, noncoherent DMA, write-combined memory, IRAM pools, and SG fallbacks.
- Important symbols: `struct snd_malloc_ops`, entrypoints `snd_dma_alloc_dir_pages()`, `snd_dma_alloc_pages_fallback()`, `snd_dma_free_pages()`, `snd_dma_buffer_mmap()`, `snd_dma_buffer_sync()`, `snd_sgbuf_get_*()`.
- Integration: allocator dispatch is driven by `dmab->dev.type` into `snd_dma_ops[]`; several backends depend on `CONFIG_HAS_DMA`, `CONFIG_SND_DMA_SGBUF`, `CONFIG_GENERIC_ALLOCATOR`, and x86 WC helpers.
- Key behavior: allocates page-aligned sizes, stores backend-specific state in `dmab->private_data`, supports devres-managed allocations, and provides address/page/chunk queries for non-linear buffers.
- Risks: backend behavior varies substantially by type and architecture. Visible bug risk: `snd_dma_wc_alloc()` frees `dmab->area` on DMA map failure even though the freshly allocated pointer is held in local `p`, not yet stored by the caller.
- Study notes: the SG fallback path manually assembles page arrays, SG tables, DMA mapping, and a vmap; the noncontiguous backend adds explicit CPU/device sync hooks when `dma_need_sync()` says they are required.
