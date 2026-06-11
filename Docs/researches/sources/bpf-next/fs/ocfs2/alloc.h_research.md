# Research: sources/bpf-next/fs/ocfs2/alloc.h

Source group: `group-003638-386ebe28dc0c`
Grouped report: `Docs/researches/groups/group-003638-386ebe28dc0c_research.md`

## `sources/bpf-next/fs/ocfs2/alloc.h`
- Purpose: public interface and shared inline helpers for the OCFS2 allocation/extent-tree engine implemented in `alloc.c`.
- Important symbols/configuration:
  - `OCFS2_MAX_XATTR_TREE_LEAF_SIZE`: xattr-tree leaf size cap used by xattr extent-tree ops.
  - `struct ocfs2_extent_tree`: generic root handle carrying operations table, root buffer/list, caching info, journal-access function, root object pointer, optional per-leaf cluster cap, and deferred dealloc context.
  - Init entry points: `ocfs2_init_dinode_extent_tree`, `ocfs2_init_xattr_tree_extent_tree`, `ocfs2_init_xattr_value_extent_tree`, `ocfs2_init_dx_root_extent_tree`, `ocfs2_init_refcount_extent_tree`.
  - Mutation APIs: `ocfs2_insert_extent`, `ocfs2_add_clusters_in_btree`, `ocfs2_split_extent`, `ocfs2_change_extent_flag`, `ocfs2_mark_extent_written`, `ocfs2_remove_extent`, `ocfs2_remove_btree_range`.
  - Truncate/dealloc APIs: truncate-log init/flush/recovery, `ocfs2_commit_truncate`, `ocfs2_run_deallocs`, cache helpers.
  - Path API: `struct ocfs2_path`, `struct ocfs2_path_item`, path macros, navigation/journal helpers, subtree-root finder.
  - Inline helpers:
    - `ocfs2_extend_meta_needed()`: worst-case metadata reservation formula (`tree_depth + 2`).
    - `ocfs2_rec_clusters()`: hides leaf/interior record layout difference.
    - `ocfs2_is_empty_extent()`: leaf-empty sentinel test.
- Dependencies:
  - Exposes interfaces tied to OCFS2 journaling (`handle_t`, `ocfs2_journal_access_func`), buffer heads, inode/superblock types, extent-list/record on-disk structs, and dealloc/path structs.
  - Consumers must already understand OCFS2 metadata layout and locking/transaction discipline.
- Integration role:
  - Acts as the boundary between allocation-tree internals and the rest of OCFS2. Other filesystem modules build an `ocfs2_extent_tree`, reserve metadata as needed, and call these APIs for extent insertion/removal, truncate handling, and zeroing.
  - The header also standardizes path-based tree traversal and delayed-dealloc data passing across modules.
- Risks:
  - The API exposes low-level mutable structures (`ocfs2_extent_tree`, `ocfs2_path`) directly, so callers can violate invariants if they misuse root/list/path state.
  - `ocfs2_extend_meta_needed()` is intentionally pessimistic; callers relying on it for exact sizing may over-reserve.
  - `ocfs2_is_empty_extent()` is only valid for leaf semantics, but the signature alone does not enforce that constraint.
  - Fixed `OCFS2_MAX_PATH_DEPTH` means callers and on-disk format must stay aligned.
- Study notes:
  - This header is most useful as a map of the subsystem: tree abstraction, path abstraction, dealloc/truncate side channels, and the small inline rules that explain many decisions in `alloc.c`.
  - Pay special attention to which helpers require a fully initialized `ocfs2_extent_tree` versus a path rooted at a specific extent list.
