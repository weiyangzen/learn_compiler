# Research: sources/bpf-next/sound/core/pcm_memory.c

Source group: `group-004209-7f9402d57a49`
Grouped report: `Docs/researches/groups/group-004209-7f9402d57a49_research.md`

## `sources/bpf-next/sound/core/pcm_memory.c`
- Purpose: PCM DMA buffer preallocation, managed-buffer setup, dynamic allocation/free, and procfs-facing prealloc tuning.
- Configuration/module params: `preallocate_dma`, `maximum_substreams`, `max_alloc_per_card`, and hard minimum fallback size `snd_minimum_buffer` control eager allocation policy and card-wide accounting.
- Important allocation flow: `do_alloc_pages()` reserves per-card byte budget under `card->memory_mutex`, picks DMA direction from stream type, calls `snd_dma_alloc_dir_pages()`, and corrects accounting if actual size differs; `do_free_pages()` reverses accounting then frees.
- Preallocation behavior: `preallocate_pcm_pages()` halves requested size on `-ENOMEM` unless `no_fallback`; `preallocate_pages()` stores DMA device metadata, optionally allocates initial pages, sets `buffer_bytes_max`, proc entries, and `managed_buffer_alloc`.
- Managed/dynamic buffer APIs: `snd_pcm_set_managed_buffer(_all)` mark substreams so core allocates before `hw_params`; `snd_pcm_lib_malloc_pages()` chooses preallocated vs fresh DMA buffer and binds it to runtime; `snd_pcm_lib_free_pages()` releases only non-preallocated runtime buffers.
- Procfs integration under `CONFIG_SND_VERBOSE_PROCFS`: `prealloc` and `prealloc_max` entries expose/allow resizing with runtime-open exclusion via `pcm->open_mutex`.
- Integration role: used from `pcm_native.c` during `snd_pcm_hw_params()` / `hw_free()` for managed buffers; depends on substream DMA metadata being initialized earlier.
- Risks/study notes: card-wide memory accounting must stay balanced across partial failures; fixed-size preallocation (`dma_max == 0`) deliberately turns later oversize allocations into hard `-ENOMEM`; procfs resizing swaps DMA buffers only when no runtime exists.
