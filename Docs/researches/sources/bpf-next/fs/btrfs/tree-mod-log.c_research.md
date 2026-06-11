# Research: sources/bpf-next/fs/btrfs/tree-mod-log.c

Source group: `group-003548-403150f49bef`
Grouped report: `Docs/researches/groups/group-003548-403150f49bef_research.md`

## `sources/bpf-next/fs/btrfs/tree-mod-log.c`
Purpose: implements Btrfs tree modification logging so readers can reconstruct older logical views of internal tree blocks and roots while concurrent writers mutate extent/subvolume trees.

Important symbols/configuration: `tree_mod_elem` is the core log record keyed by `(logical, seq)` and carries op-specific payload for key removal/replacement, key moves, and root replacement. `btrfs_get_tree_mod_seq()` / `btrfs_put_tree_mod_seq()` manage active readers via `btrfs_seq_list`, toggling `BTRFS_FS_TREE_MOD_LOG_USERS` and garbage-collecting log entries older than the lowest active sequence. `tree_mod_dont_log()` and `tree_mod_need_log()` gate logging, notably skipping leaves and trees outside extent/subvolume ownership via `skip_eb_logging()`. Mutation entrypoints are `btrfs_tree_mod_log_insert_key()`, `_insert_move()`, `_insert_root()`, `_eb_copy()`, and `_free_eb()`. Read-side reconstruction is handled by `tree_mod_log_search*()`, `tree_mod_log_rewind()`, `btrfs_tree_mod_log_rewind()`, `btrfs_get_old_root()`, and `btrfs_old_root_level()`.

Dependencies: relies on `btrfs_fs_info` fields such as `tree_mod_log`, `tree_mod_seq`, `tree_mod_seq_list`, `tree_mod_log_lock`, and flags; extent-buffer accessors from `accessors.h`; tree IO helpers like `read_tree_block()`, `alloc_dummy_extent_buffer()`, `btrfs_clone_extent_buffer()`, and lock helpers. Uses kernel rbtree/list primitives and atomic counters.

Integration role: sits between tree mutation code and historical readers such as backref walkers/root lookups. Writers emit enough inverse operations that readers with a saved `time_seq` can clone or synthesize a node/root and replay changes backward to a stable prior state.

Risks: correctness depends on strict sequencing and lock discipline; many paths optimistically allocate before locking and then suppress allocation failures if logging became unnecessary. Rewind logic has many invariants (`BUG_ON`, `ASSERT`, `WARN_ON`) around slot bounds and move semantics; malformed or inconsistent logs can crash or warn. Search ordering is intentionally reversed on `logical`/`seq` comparisons, so it is easy to misread. `btrfs_get_old_root()` explicitly handles races where more log entries appear after reading a block.

Study notes: trace one full lifecycle: acquire seq, mutate node/root, search log by `(logical,time_seq)`, clone/synthesize buffer, then rewind inverse ops until sequence cutoff. Pay attention to special handling of `BTRFS_MOD_LOG_ROOT_REPLACE` and `BTRFS_MOD_LOG_KEY_REMOVE_WHILE_FREEING`, which drive reconstruction of older roots and emptied nodes.
