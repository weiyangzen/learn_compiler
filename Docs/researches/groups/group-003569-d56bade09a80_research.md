## `sources/bpf-next/fs/ext4/extents.c`
Purpose: this is ext4’s main on-disk extent-tree engine. It owns extent-tree validation, lookup, insert/split/merge, block mapping/allocation, extent conversion between written and unwritten, truncation/punch/collapse/insert range operations, fiemap support, and some fast-commit replay helpers.

Important symbols and configuration:
- Tree integrity and metadata checksum path: `ext4_extent_block_csum_*()`, `__ext4_ext_check()`, `ext4_valid_extent_entries()`.
- Path lifecycle: `ext4_ext_path_brelse()`, `ext4_ext_drop_refs()`, `ext4_free_ext_path()`, `ext4_find_extent()`.
- Journaling + write access: `ext4_ext_get_access()`, `__ext4_ext_dirty()`, `ext4_datasem_ensure_credits()`.
- Tree mutation primitives: `ext4_ext_insert_index()`, `ext4_ext_split()`, `ext4_ext_grow_indepth()`, `ext4_ext_create_new_leaf()`, `ext4_ext_correct_indexes()`, `ext4_ext_try_to_merge*()`.
- Mapping/allocation hot path: `ext4_ext_map_blocks()`, `ext4_ext_handle_unwritten_extents()`, `ext4_ext_convert_to_initialized()`, `ext4_split_convert_extents()`.
- Space removal / reshape: `ext4_ext_remove_space()`, `ext4_ext_rm_leaf()`, `ext4_ext_rm_idx()`, `ext4_ext_shift_extents()`, `ext4_collapse_range()`, `ext4_insert_range()`.
- User-visible range ops: `ext4_fallocate()`, `ext4_zero_range()`, `ext4_do_fallocate()`.
- Replay / repair helpers: `ext4_ext_replay_update_ex()`, `ext4_ext_replay_shrink_inode()`, `ext4_ext_replay_set_iblocks()`, `ext4_ext_clear_bb()`.
- Debug/test hooks: `EXT4_EXT_MAY_ZEROOUT`, `AGGRESSIVE_TEST`, `CHECK_BINSEARCH`, `EXTENTS_STATS`, `KUNIT_STATIC_STUB_REDIRECT`, `EXPORT_SYMBOL_FOR_EXT4_TEST(...)`.

Dependencies:
- Heavy coupling to ext4 journaling and metadata update helpers (`jbd2`, `ext4_jbd2.h`).
- Relies on the in-memory extent status cache via `ext4_es_*()` for fast lookup/cache invalidation.
- Integrates with fiemap/iomap, quota, page cache invalidation, delayed allocation, bigalloc cluster accounting, and tracepoints.
- Uses inode locking contracts explicitly: `i_rwsem`, `i_data_sem`, invalidate lock, and assumptions around page-cache eviction.

Integration role:
- This is the authoritative bridge between logical file-block operations and ext4’s persistent extent tree.
- `ext4_ext_map_blocks()` is the central dispatcher used by lookup, write allocation, unwritten conversion, hole reporting, and replay-adjacent paths.
- Range-manipulation operations reuse the same primitives: split extents, remove blocks, shift surviving extents, then update caches/inode size/journal state.

Risks and sharp edges:
- Many corruption guards are `BUG_ON()`/`WARN_ON()` backed; bad invariants can escalate to hard failure instead of graceful error.
- Tree edits depend on exact ordering of journal access, checksum reset/recompute, and extent-status invalidation; stale ES cache would be dangerous.
- `ext4_datasem_ensure_credits()` may drop `i_data_sem` during restart, so callers must rely on stronger exclusion when modifying large ranges.
- Bigalloc/pending-reservation handling is subtle; functions like `get_implied_cluster_alloc()`, `ext4_rereserve_cluster()`, and partial-cluster logic are easy bug surfaces.
- Replay helpers call dirtying paths with `NULL` handles in some cases, which is intentional here but worth tracing carefully.

Study notes:
- Best reading order: `ext4_find_extent()` -> `ext4_ext_map_blocks()` -> unwritten conversion helpers -> `ext4_ext_insert_extent()` -> split/grow helpers.
- For deallocation, follow `ext4_ext_remove_space()` -> `ext4_ext_rm_leaf()` -> `ext4_remove_blocks()`.
- For fallocate behavior, compare `ext4_do_fallocate()`, `ext4_zero_range()`, `ext4_collapse_range()`, and `ext4_insert_range()`.
- Keep separate the on-disk extent tree here from the in-memory extent-status tree in `extents_status.c`.

## `sources/bpf-next/fs/ext4/extents_status.c`
Purpose: implements ext4’s in-memory extent-status tree and pending-reservation tree. This cache tracks written, unwritten, delayed, and hole ranges per inode, supports fast map/fiemap/seek decisions, and maintains bigalloc delayed-reservation accounting.

Important symbols and configuration:
- Core RB-tree operations: `__es_tree_search()`, `__es_insert_extent()`, `__es_remove_extent()`, `ext4_es_lookup_extent()`.
- Public update APIs:
  - `ext4_es_insert_extent()` for authoritative status changes.
  - `ext4_es_cache_extent()` for non-destructive caching of on-disk information.
  - `ext4_es_remove_extent()` for invalidation/removal.
  - `ext4_es_insert_delayed_extent()` for delayed allocation bookkeeping.
- Search helpers: `ext4_es_find_extent_range()`, `ext4_es_scan_range()`, `ext4_es_scan_clu()`.
- Shrinker/memory pressure path: `ext4_es_register_shrinker()`, `ext4_es_unregister_shrinker()`, `__es_shrink()`, `es_reclaim_extents()`, `ext4_clear_inode_es()`.
- Bigalloc pending reservation machinery: `__insert_pending()`, `__remove_pending()`, `__revise_pending()`, `get_rsvd()`.
- Debug/validation: `ES_AGGRESSIVE_TEST`, `ext4_es_insert_extent_check()`, `KUNIT_STATIC_STUB_REDIRECT` include presence, tracepoints, proc/seq stats.

Dependencies:
- Uses `i_es_lock` for tree/pending-tree consistency.
- Coupled to delayed allocation, bigalloc cluster geometry, reservation accounting, and fast-commit replay state.
- Depends on on-disk extent lookup only in aggressive validation mode, to cross-check cache correctness.
- Maintains shrinker stats with `percpu_counter` and inode enrollment on `s_es_list`.

Integration role:
- This is the first-level mapping cache that ext4 trusts during block mapping.
- It simplifies hole vs delayed-range detection for fiemap/seek/writeback and reduces repeated traversal of the on-disk extent tree.
- It also encodes reservation side effects: when delayed extents become allocated or are removed, reservation counts and pending cluster state are revised here.

Risks and sharp edges:
- Consistency assumptions are explicitly strict: callers modifying extent mappings must synchronize with `i_data_sem`, and often with `i_rwsem`/invalidate lock/page-cache eviction.
- `ext4_es_cache_extent()` is intentionally weaker than `ext4_es_insert_extent()`; using the wrong API could silently preserve conflicting state.
- Shrinker reclaims only discretionary entries; delayed entries are “must keep.” Memory-pressure behavior therefore depends on status mix and reference bits.
- Reservation counting for bigalloc is complex and split across remove/insert/pending-tree logic; off-by-one or cluster-boundary mistakes would affect quota/space accounting.
- During fast-commit replay, many ES operations bail out early, so replay code must rebuild or tolerate missing cache state.

Study notes:
- Distinguish two trees: extent-status RB tree per inode, and pending-reservation RB tree for bigalloc.
- Read `ext4_es_insert_extent()` and `ext4_es_remove_extent()` together; they are the main correctness boundary.
- `__revise_pending()` explains when allocated extents should create/cancel pending cluster reservations.
- The large file comment at the top is operationally important: it states the locking and cache-consistency contract this file relies on.

## `sources/bpf-next/fs/ext4/extents_status.h`
Purpose: shared definitions for the extent-status subsystem: bit encoding, core structs, inline status helpers, and exported API declarations.

Important symbols and configuration:
- Bit packing into `extent_status.es_pblk`: `ES_SHIFT`, `ES_MASK`, `EXTENT_STATUS_*`, `ES_TYPE_MASK`, `ES_TYPE_VALID()`.
- Core structs: `extent_status`, `ext4_es_tree`, `ext4_es_stats`, `pending_reservation`, `ext4_pending_tree`.
- Inline classifiers and mutators: `ext4_es_status()`, `ext4_es_type()`, `ext4_es_is_*()`, `ext4_es_set/clear_referenced()`, `ext4_es_pblock()`, `ext4_es_store_pblock()`, `ext4_es_store_pblock_status()`.
- Public API surface for insert/cache/remove/lookup/scan/shrinker/pending operations.

Dependencies:
- Assumes `ext4_fsblk_t` has enough high bits to store status flags; the `.c` side enforces this with `BUILD_BUG_ON(ES_SHIFT < 48)`.
- Tied to RB-tree-based implementations and ext4 inode/sb types defined elsewhere.

Integration role:
- This header defines the contract used by both the extent-tree code (`extents.c`) and the status-cache implementation (`extents_status.c`).
- The packed-flag design lets one field carry both physical block identity and in-memory state, minimizing object size.

Risks and study notes:
- Status bits are mutually exclusive except `REFERENCED`; callers must not compose multiple type bits.
- `~ES_MASK` is used as a sentinel physical value for non-mapped states such as delayed/hole; readers need to use helpers like `ext4_es_show_pblock()`.
- The most important conceptual split is: on-disk extents live elsewhere; `extent_status` is purely in-memory cached/accounting state.
