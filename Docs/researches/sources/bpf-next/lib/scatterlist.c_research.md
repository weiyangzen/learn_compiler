# Research: sources/bpf-next/lib/scatterlist.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/scatterlist.c`
- Purpose: core scatter/gather list support for the kernel: counting entries, allocating/freeing chained `sg_table`s, building SGs from pages/iterators, iterating page mappings, and copying/zeroing through SGs.
- Important symbols: `sg_nents*()`, `sg_last()`, `sg_init_table()/sg_init_one()`, `__sg_alloc_table()/__sg_free_table()`, `sg_alloc_table_from_pages_segment()`, `sg_alloc_append_table_from_pages()`, `sg_miter_*()`, `sg_copy_*()`, `extract_iter_to_sg()`. `sg_kmalloc()/sg_kfree()` hide special handling for `SG_MAX_SINGLE_ALLOC`.
- Dependencies/config: tightly coupled to `linux/scatterlist.h` conventions (`sg_next`, chain markers, `sg_dma_len`, `sg_set_page`), memory allocators, highmem mapping (`kmap*`/`kunmap*`), `iov_iter`, folio/xarray iterators, and `CONFIG_SGL_ALLOC` / `CONFIG_ARCH_NO_SG_CHAIN`.
- Integration role: foundational plumbing used by DMA, block, net, filesystem, and userspace-I/O paths; also bridges `iov_iter` abstractions into SG tables for lower layers.
- Risks: many edge conditions are correctness-critical: chain entry accounting, preallocated first chunk semantics, `max_segment` page alignment, restoring previous length on append failure, and iterator cleanup for pinned user pages. Mapped vs physical split between `sg->length` and `sg_dma_len()` is a recurring study point.
- Study notes: trace the lifecycle `__sg_alloc_table()` -> use/chaining -> `__sg_free_table()` first. Then study `sg_miter_*()` state transitions (`__offset`, `__remaining`, `consumed`) and finally the iterator extraction helpers, which differ mainly by ownership/pinning model.
