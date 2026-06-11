# Research: sources/bpf-next/drivers/md/dm-vdo/memory-alloc.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/memory-alloc.c`
- Purpose: tracked allocation layer over `kmalloc`/`vmalloc`, plus thread-level “allocation allowed” tracking and module-wide memory accounting.
- Important symbols/config:
  - Allocation-permission tracking: `allocating_threads`, `allocations_allowed`, `vdo_register_allocating_thread`, `vdo_unregister_allocating_thread`.
  - Memory stats: `memory_stats` with kmalloc/vmalloc bytes/blocks and peak usage.
  - Allocation policy: `use_kmalloc(size <= PAGE_SIZE)`.
  - Main APIs: `vdo_allocate_memory`, `vdo_allocate_memory_nowait`, `vdo_free`, `vdo_reallocate_memory`, `vdo_duplicate_string`, `vdo_get_memory_stats`, `vdo_report_memory_usage`.
- Dependencies/integration:
  - Uses thread registry helpers, logger/assert infrastructure, kernel slab/vmalloc APIs, and `memalloc_noio_save/restore`.
  - Most other files in this subset allocate through these helpers/macros.
- Risks:
  - Vmalloc tracking keeps a linked list and does linear search on free.
  - `remove_vmalloc_block()` logs if pointer is missing, but still proceeds to `vfree()` in caller; mismatch indicates tracking corruption.
  - Allocation paths may sleep/retry for up to about one second; unsuitable for atomic context.
- Study notes:
  - Restricted threads automatically enter `memalloc_noio` scope, preventing reclaim-triggered I/O recursion.
  - Accounting tracks actual allocated size (`ksize`, `PAGE_ALIGN`), not requested size.
