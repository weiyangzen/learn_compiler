# Research: sources/bpf-next/fs/ocfs2/alloc.c

Source group: `group-003638-386ebe28dc0c`
Grouped report: `Docs/researches/groups/group-003638-386ebe28dc0c_research.md`

## `sources/bpf-next/fs/ocfs2/alloc.c`
- Purpose: core OCFS2 extent-tree allocator/mutator implementation. It manages insert, split, merge, rotation, growth/shrink of on-disk extent B-trees; delayed metadata deallocation; truncate-log replay/flush; inline-data conversion; partial-cluster zeroing for truncate/punch; and filesystem trim over the global bitmap.
- Important symbols/configuration:
  - `struct ocfs2_extent_tree_operations` plus per-root implementations for dinodes, xattr value/tree, directory index root, and refcount tree. This abstracts root-field access (`last_eb_blk`, cluster counters, root extent list, extent-map hooks, optional contiguity rules).
  - Path/navigation helpers: `ocfs2_path`, `ocfs2_new_path*`, `ocfs2_find_path`, `ocfs2_find_leaf`, `ocfs2_find_cpos_for_left_leaf`, `ocfs2_find_cpos_for_right_leaf`, `ocfs2_find_subtree_root`.
  - Extent insert pipeline: `ocfs2_figure_insert_type` -> optional `ocfs2_grow_tree` / `ocfs2_rotate_tree_right` / `ocfs2_append_rec_to_path` -> `ocfs2_insert_path` -> `ocfs2_do_insert_extent` -> public `ocfs2_insert_extent`.
  - Extent mutation/removal pipeline: `ocfs2_split_extent`, `ocfs2_change_extent_flag`, `ocfs2_mark_extent_written`, `ocfs2_remove_extent`, `ocfs2_remove_btree_range`, `ocfs2_commit_truncate`.
  - Tree-shape maintenance: `ocfs2_add_branch`, `ocfs2_shift_tree_depth`, `ocfs2_rotate_subtree_right/left`, `ocfs2_rotate_tree_left/right`, `ocfs2_update_edge_lengths`, `ocfs2_adjust_rightmost_records`.
  - Truncate log: `ocfs2_truncate_log_append`, `__ocfs2_flush_truncate_log`, recovery helpers, delayed flush worker/scheduler.
  - Deferred free lists: `ocfs2_cached_block_free`, `ocfs2_per_slot_free_list`, `ocfs2_run_deallocs`, `ocfs2_reuse_blk_from_dealloc`.
  - Inline-data and zeroing helpers: `ocfs2_convert_inline_data_to_extents`, `ocfs2_zero_range_for_truncate`, `ocfs2_map_and_dirty_folio`.
  - Trim path: `ocfs2_trim_group`, `ocfs2_trim_mainbm`, `ocfs2_trim_fs`.
- Dependencies:
  - Journaling/transactions: `handle_t`, `ocfs2_start_trans`, `ocfs2_extend_trans`, `ocfs2_journal_access_*`, `ocfs2_journal_dirty`, JBD2 credit inspection and flush/commit helpers.
  - Metadata validation and endian-safe on-disk layout handling: `ocfs2_validate_meta_ecc`, `OCFS2_IS_VALID_*`, `cpu_to_le*` / `le*_to_cpu`.
  - Allocator/refcount/inode/xattr/extent-map subsystems via includes and direct calls such as `ocfs2_claim_metadata`, `__ocfs2_claim_clusters`, `ocfs2_extent_map_insert_rec`, `ocfs2_lock_refcount_tree`, `ocfs2_decrease_refcount`, `ocfs2_get_system_file_inode`.
  - MM/writeback pieces: folios, `walk_page_buffers`, `filemap_fdatawrite_range`.
- Integration role:
  - This is the central mutator for OCFS2 space mapping. Higher-level file/xattr/refcount code initializes an `ocfs2_extent_tree` for the relevant root and then uses this file for structural changes while journal access, extent-map updates, truncate logging, quota accounting, and refcount handling are coordinated here.
  - The extent-tree abstraction lets the same algorithms serve multiple on-disk tree roots with only root-specific callbacks.
- Risks:
  - Many invariants are enforced with `BUG_ON`/`mlog_bug_on_msg`; malformed in-memory state often crashes rather than returning an error.
  - Tree operations are highly stateful: path objects may become invalid after growth/rotation/split and must be rebuilt (`ocfs2_reinit_path` is used frequently).
  - Empty-extent sentinel semantics are subtle: only valid in leaf position 0, and many rotations/merges assume that uniqueness.
  - Correct transaction credit sizing is critical; several helpers extend handles mid-operation, and missed re-journaling after extension is a recurring concern called out in comments.
  - Rightmost-edge bookkeeping (`last_eb_blk`, `h_next_leaf_blk`, parent `e_int_clusters`) is easy to break and affects subsequent searches/appends.
  - Truncate-log safety depends on journal flush ordering to avoid double-free during crash replay; this file contains that protection explicitly.
  - Reuse of just-freed extent blocks from delayed dealloc is optimization-sensitive and assumes prior metadata estimates were correct.
- Study notes:
  - Read in layers: first `ocfs2_extent_tree_operations` and init functions, then path traversal, then insert/grow/rotate, then split/merge/remove, then truncate-log/dealloc utilities.
  - Distinguish leaf vs interior record semantics: `e_leaf_clusters`/flags for leaves, `e_int_clusters` for interior nodes; `ocfs2_rec_clusters()` is the key adapter.
  - Rightmost-leaf behavior is special almost everywhere; many helpers operate specifically on “rightmost” paths/leaves.
  - Error handling mixes corruption detection (`ocfs2_error`, `-EROFS`, `-EFSCORRUPTED`) with logic assertions (`BUG_ON`), so caller expectations differ by path.
