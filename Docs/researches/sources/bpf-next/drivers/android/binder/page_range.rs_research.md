# Research: sources/bpf-next/drivers/android/binder/page_range.rs

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/page_range.rs`
- Purpose: manages a per-process Binder mmap-backed page array whose unused pages can be reclaimed by a kernel shrinker under memory pressure.
- Important symbols: `Shrinker` wraps kernel `shrinker` plus `list_lru`; `ShrinkablePageRange` owns `mm`, `mm_lock`, and page metadata; `PageInfo` stores `lru`, optional `Page`, and back-pointer to the range; C callbacks are `rust_shrink_count`, `rust_shrink_scan`, `rust_shrink_free_page`.
- Dependencies: uses kernel MM/VMA APIs, `MmWithUser`, Binder `Process` mapping logic, and raw FFI bindings for shrinker/list_lru/zap operations.
- Integration role: `Process::create_mapping`, `buffer_alloc`, and `buffer_raw_free` use this object to register the Binder VMA, mark page ranges in use, and later make them reclaimable.
- Risks: heavy unsafe/raw-pointer code, strict lock ordering (`mmap lock` -> spinlock -> lru lock), and lifetime coupling between VMA private data and `ShrinkablePageRange`. Shrinker callback intentionally unlocks the LRU lock mid-flow, so stale-pointer discipline is critical.
- Study notes: `use_range`/`use_page_slow` show the allocation/map path; `stop_using_range` and `rust_shrink_free_page` show the reclaim path. `check_vma` is the main guard against touching the wrong VMA.
