# Research: sources/bpf-next/fs/ext4/mballoc.c

Source group: `group-003573-565b9cc79445`
Grouped report: `Docs/researches/groups/group-003573-565b9cc79445_research.md`

## `sources/bpf-next/fs/ext4/mballoc.c`
Purpose: ext4’s multiblock allocator implementation. It manages allocation, preallocation, free-space accounting, buddy-cache initialization, discard/TRIM, and debug/stat reporting. The file is the allocator’s execution core, not just helpers.

Important symbols/configuration:
- Slab caches: `ext4_pspace_cachep`, `ext4_ac_cachep`, `ext4_free_data_cachep`, plus `ext4_groupinfo_caches[]` for per-group metadata sizing by block size.
- Core state machines:
  - `ext4_allocation_context` drives one allocation request.
  - Criteria progression: `CR_POWER2_ALIGNED` -> `CR_GOAL_LEN_FAST` -> `CR_BEST_AVAIL_LEN` -> `CR_GOAL_LEN_SLOW` -> `CR_ANY_FREE`.
  - `ac_status` transitions through `AC_STATUS_CONTINUE/FOUND/BREAK`.
- Buddy/bitmap primitives: `mb_test_bit`, `mb_set_bit`, `mb_find_next_zero_bit`, `mb_find_buddy`, `mb_mark_used`, `mb_free_blocks`, `mb_find_extent`.
- Optimized scan indices: per-order xarrays `s_mb_largest_free_orders[]` and `s_mb_avg_fragment_size[]`, maintained by `mb_set_largest_free_order()` and `mb_update_avg_fragment_size()`.
- Tunables/defaults consumed here: `s_mb_min_to_scan`, `s_mb_max_to_scan`, `s_mb_order2_reqs`, `s_mb_group_prealloc`, `s_mb_stream_request`, `s_mb_max_linear_groups`, `s_mb_best_avail_max_trim_order`, `s_mb_prefetch`, `s_mb_prefetch_limit`.
- Debug/test gates:
  - `DOUBLE_CHECK` mirrors bitmap state for corruption detection.
  - `AGGRESSIVE_CHECK` validates buddy invariants in `__mb_check_buddy()`.
  - KUnit exports expose internals such as `mb_mark_used_test`, `ext4_mb_load_buddy_test`, `ext4_mb_mark_context`.

Dependencies:
- Heavy coupling to ext4 internals from `ext4.h`, `ext4_jbd2.h`, journal handles, quota, flex_bg, cluster conversions, inode/group helpers, tracepoints, xarray, folios, per-cpu counters, workqueues.
- Uses block bitmaps from disk and a synthetic in-memory buddy cache inode (`s_buddy_cache`).

Integration role:
- Main entrypoint is `ext4_mb_new_blocks()`: quota/free-cluster reservation -> optional PA reuse -> request normalization -> group scan/buddy allocation -> on-disk bitmap update via `ext4_mb_mark_diskspace_used()` -> PA lifecycle/accounting.
- Freeing path: `ext4_free_blocks()` / `ext4_mb_clear_bb()` update disk bitmap, defer reuse when needed through `ext4_free_data` trees/lists, later committed by `ext4_process_freed_data()`.
- Mount lifecycle: `ext4_mb_init()` builds allocator state and caches; `ext4_mb_release()` tears it down.
- Maintenance paths: prefetch (`ext4_mb_prefetch*`), discard/TRIM (`ext4_discard_work`, `ext4_trim_fs`), preallocation discard, `/proc`/seq statistics.

Risks:
- Very concurrency-sensitive: correctness depends on group lock, PA locks, inode PA tree locks, locality-group mutexes, folio references, and RCU list removal ordering.
- Buddy/on-disk/PA consistency is manually maintained; corruption paths often mark group bitmap corrupt and continue with degraded trust.
- Allocation policy mutates request size (`CR_BEST_AVAIL_LEN`, normalization), so callers must tolerate shorter or repositioned allocations.
- Fast-commit replay has special simplified allocation/free logic; divergence from normal path is a correctness hotspot.
- Many retry/fallback paths hide partial failure; study `ext4_mb_discard_allocated_blocks()`, `ext4_mb_try_best_found()`, and `ext4_mb_discard_preallocations_should_retry()` closely.

Study notes:
- Read in this order: `ext4_mb_initialize_context()` -> `ext4_mb_use_preallocated()` -> `ext4_mb_normalize_request()` -> `ext4_mb_regular_allocator()` -> `ext4_mb_mark_diskspace_used()` -> `ext4_mb_release_context()`.
- For free-space structure understanding, pair `ext4_mb_generate_buddy()`, `mb_mark_used()`, and `mb_free_blocks()`.
- For scan optimization, compare `ext4_mb_scan_groups_linear()` vs the xarray-based `*_p2_aligned`, `*_goal_fast`, `*_best_avail`.
- The long top-of-file comments are operational design notes, not stale boilerplate; they explain the intended invariants and lock ordering.
