# Research: sources/bpf-next/fs/btrfs/defrag.c

Source group: `group-003531-54785df7f919`
Grouped report: `Docs/researches/groups/group-003531-54785df7f919_research.md`

## `sources/bpf-next/fs/btrfs/defrag.c`
- Purpose: file and tree defragmentation implementation, including auto-defrag inode scheduling, target-range selection, page/extent preparation, and optional recompression during defrag.
- Important symbols/config:
  - Auto-defrag queueing: `struct inode_defrag`, `btrfs_add_inode_defrag()`, `btrfs_pick_defrag_inode()`, `btrfs_run_defrag_inodes()`, `btrfs_cleanup_defrag_inodes()`.
  - Tree/metadata defrag: `btrfs_defrag_root()`, `btrfs_defrag_leaves()`, `btrfs_realloc_node()`.
  - File-extent discovery: `defrag_get_extent()`, `defrag_lookup_extent()`, `defrag_collect_targets()`, `defrag_check_next_extent()`.
  - Page preparation and marking: `defrag_prepare_one_folio()`, `defrag_one_locked_target()`, `defrag_one_range()`, `defrag_one_cluster()`.
  - Main entrypoint: `btrfs_defrag_file()`.
  - Tunables/constants: `BTRFS_DEFRAG_BATCH`, `CLUSTER_SIZE`, default `extent_thresh` fallback to `SZ_256K`.
- Dependencies:
  - Uses `ctree` search helpers, extent-map lookups, ordered extents, extent bits (`EXTENT_DELALLOC`, `EXTENT_DEFRAG`), page cache/readahead, and compression validation from `compression.h`.
- Integration role:
  - Auto-defrag background work records inodes by root/inode/transid and later drives `btrfs_defrag_file()`.
  - File defrag converts candidate extents back to delalloc so normal writeback can rewrite them into fewer/better extents, optionally with forced compression or no-compression.
  - Metadata/root defrag re-COWs tree leaves/nodes to improve physical locality of blocks relative to key order.
- Risks:
  - The code is lock-heavy and carefully avoids deadlocks by rechecking extent maps after locking folios/extents and by skipping ranges already marked delalloc.
  - Transparent huge-page folios are rejected unless experimental support is enabled.
  - Target collection intentionally ignores some extents (prealloc, holes, older generations, full-capacity extents), so “defrag” here is selective, not blanket rewriting.
  - Compression-related defrag mutates inode defrag-compression fields under inode lock and relies on later writeback to realize the new layout.
- Study notes:
  - `defrag_collect_targets()` is the policy heart: it decides what is worth rewriting.
  - `btrfs_defrag_file()` mainly orchestrates cluster scanning, locking, and accounting; the actual rewrite is induced by setting delalloc/dirty state, not by writing extents directly here.
  - `newer_than` is used both for auto-defrag prioritization and for pruning old extents from search.
