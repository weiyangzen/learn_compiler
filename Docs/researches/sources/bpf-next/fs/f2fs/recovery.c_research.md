# Research: sources/bpf-next/fs/f2fs/recovery.c

Source group: `group-003580-e384b68b06ae`
Grouped report: `Docs/researches/groups/group-003580-e384b68b06ae_research.md`

## `sources/bpf-next/fs/f2fs/recovery.c`

Purpose: implements roll-forward recovery for fsynced F2FS metadata/data after checkpoint boundaries, including scanning recoverable node chains, reconstructing missing inodes/dentries, replaying data block mappings, and final checkpointing.

Important symbols/configuration:
- `f2fs_space_for_roll_forward()` bounds recovery by free blocks and `max_rf_node_blocks`.
- `find_fsync_dnodes()` scans the warm-node current segment following `next_blkaddr_of_node()` to discover fsynced dnodes/inodes.
- `sanity_check_node_chain()` uses Floyd cycle detection to detect looped recovery chains.
- `recover_inode()`, `recover_dentry()`, `recover_quota_data()`, `recover_inline_flags()` restore inode metadata and namespace state from recovered node pages.
- `do_recover_data()` replays inline xattr/data and data block addresses into live dnodes, including conflict resolution via `check_index_in_prev_nodes()`.
- `recover_data()` performs the full scan/replay pass and then allocates fresh segments.
- `f2fs_recover_fsync_data()` is the top-level orchestration: prevent checkpoint, find fsynced nodes, optionally recover, clean caches, fix write pointers, and write a recovery checkpoint.

Dependencies:
- Depends heavily on `node.c` APIs (`f2fs_get_dnode_of_data()`, `f2fs_recover_inode_page()`, `f2fs_recover_inline_xattr()`, `f2fs_replace_block()`, etc.), segment summaries, quota, encryption/casefold naming, and checkpoint control.
- Uses warm-node current segment as the replay source and directory inode lists for namespace repair.

Integration role:
- Crash-recovery path binding checkpoint state, node footers/marks, directory operations, quota repair, and block remapping into one replay engine.
- Interprets `FSYNC` and `DENT` footer marks produced by node writeback code.

Risks:
- Recovery correctness depends on footer semantics and node chain integrity; this file contains explicit logic for scenarios where inode and dnode ordering differ across checkpoint boundaries.
- `recover_dentry()` may delete conflicting dentries and orphan prior inodes during replay; namespace conflicts are resolved destructively to restore consistency.
- `do_recover_data()` handles `NULL_ADDR`, `NEW_ADDR`, and valid addresses differently; mistakes here would leak blocks or map duplicate ownership.
- Recovery temporarily overrides read-only expectations and later restores `s_flags`; this is delicate mount-state handling.

Study notes:
- The introductory scenario comment is essential; it explains why inode recovery and dentry recovery happen separately.
- Read `find_fsync_dnodes()` together with `__write_node_folio()`/footer marks from `node.c` to see how runtime fsync metadata becomes replay input.
- `check_only` mode in `f2fs_recover_fsync_data()` is a useful control-flow split: detect recoverable state without mutating disk.
