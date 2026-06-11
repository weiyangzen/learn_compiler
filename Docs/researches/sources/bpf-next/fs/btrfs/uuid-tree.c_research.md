# Research: sources/bpf-next/fs/btrfs/uuid-tree.c

Source group: `group-003548-403150f49bef`
Grouped report: `Docs/researches/groups/group-003548-403150f49bef_research.md`

## `sources/bpf-next/fs/btrfs/uuid-tree.c`
Purpose: manages the Btrfs UUID tree, which maps subvolume UUIDs and received UUIDs to subvolume IDs and supports creation, validation, cleanup, and initial population.

Important symbols/configuration: `btrfs_uuid_to_key()` encodes a 16-byte UUID into `btrfs_key.objectid/offset` and uses `type` as the key type. `btrfs_uuid_tree_lookup()` scans a matching item’s packed `u64` subvolume IDs. `btrfs_uuid_tree_add()` inserts a new item or extends an existing item by one `u64`; `btrfs_uuid_tree_remove()` removes one subid, deleting or shrinking the item. `btrfs_uuid_tree_check_overflow()` checks whether another subid would exceed leaf payload limits. `btrfs_check_uuid_tree_entry()` validates tree entries against live roots. `btrfs_uuid_tree_iterate()` walks the UUID tree and removes stale entries. `btrfs_uuid_scan_kthread()` scans the root tree and backfills UUID entries into the UUID tree in a background thread. `btrfs_create_uuid_tree()` creates the tree root and launches the scan thread.

Dependencies: heavy use of Btrfs tree/path/transaction APIs (`btrfs_search_slot`, `btrfs_insert_empty_item`, `btrfs_extend_item`, `btrfs_truncate_item`, `btrfs_next_item`, `btrfs_start_transaction`, `btrfs_end_transaction`, `btrfs_create_tree`, `btrfs_get_fs_root`). Also depends on UUID helpers and unaligned access helpers.

Integration role: provides the persistent reverse index for subvolume UUID ioctls/lookup behavior and maintenance logic after mount or tree creation.

Risks: UUID items are variable-length arrays of `u64`; misalignment or corruption is treated as warning plus failure/skip. Iteration/removal logic intentionally restarts searches after mutation, which is safe but easy to reason about incorrectly. `btrfs_uuid_scan_kthread()` opens and closes transactions repeatedly and must carefully handle fs-closing and semaphore release. Overflow checks only validate one more `u64` against current item size.

Study notes: the on-disk format is compact but non-normalized: one UUID/type key can map to multiple subvolume IDs in a single item. Follow the rescan path: create UUID tree, start kthread, scan `BTRFS_ROOT_ITEM_KEY` entries, insert `uuid` and `received_uuid` mappings, then set `BTRFS_FS_UPDATE_UUID_TREE_GEN` on success.
