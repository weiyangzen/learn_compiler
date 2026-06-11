# Research: sources/bpf-next/fs/btrfs/ctree.c

Source group: `group-003531-54785df7f919`
Grouped report: `Docs/researches/groups/group-003531-54785df7f919_research.md`

## `sources/bpf-next/fs/btrfs/ctree.c`
- Purpose: central B-tree implementation for Btrfs metadata trees, covering path allocation, key comparison/search, copy-on-write of tree blocks, node/leaf split and balance, item insert/delete/resize, and forward/backward iteration.
- Important symbols/config:
  - Path lifecycle: `btrfs_alloc_path()`, `btrfs_release_path()`, `btrfs_free_path()`.
  - Root and COW: `btrfs_root_node()`, `btrfs_copy_root()`, `btrfs_cow_block()`, `btrfs_force_cow_block()`, `btrfs_block_can_be_shared()`, `update_ref_for_cow()`.
  - Search engine: `btrfs_bin_search()`, `btrfs_search_slot()`, `btrfs_search_old_slot()`, `read_block_for_search()`, `search_leaf()`, `setup_nodes_for_search()`.
  - Balancing/splitting: `split_node()`, `split_leaf()`, `push_node_left()`, `balance_node_right()`, `push_leaf_left()/right()`, `promote_child_to_root()`.
  - Item operations: `btrfs_insert_empty_items()`, `btrfs_insert_item()`, `btrfs_split_item()`, `btrfs_duplicate_item()`, `btrfs_extend_item()`, `btrfs_truncate_item()`, `btrfs_del_items()`, `btrfs_del_ptr()`.
  - Traversal helpers: `btrfs_next_old_leaf()`, `btrfs_previous_item()`, `btrfs_search_forward()`, `btrfs_find_next_key()`.
- Dependencies:
  - Transaction, extent buffer, tree-mod-log, qgroup, relocation, tree-checker, and accessors infrastructure.
  - Extensive use of extent buffer helpers to read/write node and leaf structures without direct pointer assumptions.
- Integration role:
  - This is the metadata mutation/search engine every Btrfs tree user depends on: inode items, extent items, checksum items, relocation, send, defrag, etc.
  - It coordinates logical tree invariants with transactional COW and backref/reference-count updates.
  - Search code explicitly supports both current trees and historical views through tree-mod-log replay.
- Risks:
  - Many corruption paths escalate to `-EUCLEAN` and transaction aborts; callers must tolerate hard-failure semantics.
  - Concurrency is subtle: lock dropping/restart via `-EAGAIN`, root lock upgrades, `need_commit_sem`, and commit-root cloning are all correctness-critical.
  - Search/modify behavior depends heavily on `btrfs_path` flags (`keep_locks`, `search_for_split`, `nowait`, `search_commit_root`, `search_for_extension`).
  - Leaf/node balancing updates parent low keys; slot-0 cases are special and easy to misread.
- Study notes:
  - Read `btrfs_search_slot()` top-to-bottom first; it is the control plane for most tree operations.
  - Then study `split_leaf()` and `btrfs_del_items()` for the two main mutation directions.
  - `check_sibling_keys()` shows a class of inter-block ordering corruption not caught by per-block tree-checker logic.
