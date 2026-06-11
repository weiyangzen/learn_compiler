# Research: sources/bpf-next/fs/btrfs/delayed-inode.c

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/delayed-inode.c`
- Purpose: manages deferred inode-item and directory-index updates in memory, batching them until transaction commit or async worker flush. It covers delayed node lifecycle, delayed dir index insert/delete trees, inode item updates, readdir/logging views, and cleanup paths.
- Important symbols: node lifecycle via `btrfs_get_delayed_node()`, `btrfs_get_or_create_delayed_node()`, `btrfs_release_delayed_node()`, list scheduling via `btrfs_queue_delayed_node()`, flush via `__btrfs_run_delayed_items()` / `btrfs_async_run_delayed_root()`, directory ops via `btrfs_insert_delayed_dir_index()` / `btrfs_delete_delayed_dir_index()`, inode update via `btrfs_delayed_update_inode()` / `__btrfs_update_delayed_inode()`.
- Dependencies/integration/risks: depends on xarray lookup/storage, rbtrees for per-node insert/delete items, delayed block reserve/qgroup metadata accounting, transaction joining, and directory item encoding. Concurrency is the main complexity: refcounts plus optional debug ref tracking, `delayed_root.lock` vs `node->mutex`, and special release paths that intentionally avoid requeueing during readdir/logging. Risks are leaked reservations (`bytes_reserved`, `index_item_leaves`), stale xarray/inode cache interactions, and partial async failure semantics where failed delayed items remain queued for retry.
