# Research: sources/bpf-next/lib/sbitmap.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/sbitmap.c`
- Purpose: scalable bitmap and bitmap-queue allocator with per-CPU allocation hints, deferred clears, shallow allocation limits, and waiter wake batching.
- Important symbols: `sbitmap_init_node()`, `sbitmap_get()`, `sbitmap_any_bit_set()`, `sbitmap_weight()`, `sbitmap_queue_init_node()`, `__sbitmap_queue_get[_batch]()`, `sbitmap_queue_clear[_batch]()`, wake/wait helpers.
- Dependencies: per-CPU storage, atomic/bit operations, wait queues, seq_file, `get_random_u32_below()`, and sbitmap header macros like `SB_NR_TO_INDEX`.
- Integration role: core allocation primitive used by queue/tag allocators where low-contention bit allocation and bounded wakeups matter.
- Risks: correctness relies on memory-ordering comments around clear/get/wakeup paths; deferred-clear batching means the visible free-state can lag until swap occurs. Round-robin and shallow-depth modes change hint semantics.
- Study notes: deferred clears are stored in `map->cleared` and merged back lazily; `sbitmap_queue` layers wake batching and wait queues over the raw bitmap, with `wake_batch` derived from depth and shallow limits.
