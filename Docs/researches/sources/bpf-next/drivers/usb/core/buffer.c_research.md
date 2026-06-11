# Research: sources/bpf-next/drivers/usb/core/buffer.c

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/core/buffer.c`
- Purpose: framework-level DMA/coherent buffer allocator for HCDs, including small DMA pool management and page-based mappings.
- Important symbols: `pool_max[]`, `usb_init_pool_max()`, `hcd_buffer_create/destroy`, `hcd_buffer_alloc/free`, and `hcd_buffer_alloc_pages/free_pages`.
- Dependencies/config: uses DMA pools, coherent DMA allocation, generic allocation pools for `localmem_pool`, and falls back to `kmalloc`/`__get_free_pages` when the HCD does not use DMA.
- Integration role: abstracts how HCDs and usbfs mmap paths obtain transfer-safe memory without each controller reinventing allocation policy.
- Risks: pool thresholds must remain compatible with `ARCH_DMA_MINALIGN`; callers must free with the same size path they allocated; `localmem_pool` and non-DMA fallbacks change returned DMA semantics.
- Study notes: the small-pool optimization is size-bucketed, while larger or page-aligned allocations go directly to coherent DMA or controller-local pools.
