# Research: sources/bpf-next/fs/ext4/extents.c

Source group: `group-003569-d56bade09a80`
Grouped report: `Docs/researches/groups/group-003569-d56bade09a80_research.md`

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
