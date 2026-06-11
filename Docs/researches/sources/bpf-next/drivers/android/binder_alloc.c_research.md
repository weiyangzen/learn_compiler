# Research: sources/bpf-next/drivers/android/binder_alloc.c

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binder_alloc.c`
- **Purpose:** C binder allocator for per-process mapped transaction buffers, including free/allocated rbtrees, page installation, LRU-based reclaim, async-space accounting, and buffer copy helpers.
- **Important symbols/config:** `binder_alloc_new_buf*`, `sanitized_size()`, `binder_install_buffer_pages()`, `binder_free_buf_locked()`, `binder_alloc_mmap_handler()`, shrinker callbacks, `binder_alloc_copy_*`, debug mask flags.
- **Dependencies:** Linux mm/vma/page APIs, rbtrees/lists/LRU, binder tracepoints, `binder_alloc.h` types.
- **Integration role:** Backend memory manager used by binder processes for transaction payload storage. Rust `copy_transaction_data()` conceptually feeds into the same allocator model on the C side.
- **Risks:** Page lifecycle is highly concurrent: mapped flag ordering uses acquire/release barriers, reclaim races with VMA teardown, and free-buffer coalescing must preserve page-LRU correctness. `sanitized_size()` is the main overflow/size hardening point.
- **Study notes:** Core flow is `binder_alloc_mmap_handler()` -> `binder_alloc_new_buf()` -> page install -> user/kernel copies -> `binder_alloc_free_buf()` -> shrinker reclaim. The async spam detector is allocator-side policy, not thread-side.
