# Research: sources/bpf-next/fs/btrfs/dir-item.c

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/dir-item.c`
- Purpose: implements directory item/xattr insertion, lookup, collision checks, deletion, and delayed dir-index insertion hookup.
- Important symbols: `insert_with_overflow()` handles hashed-item collision packing; `btrfs_insert_dir_item()` inserts the main `DIR_ITEM` and, except in the tree root, queues `btrfs_insert_delayed_dir_index()` for the `DIR_INDEX`; lookups are `btrfs_lookup_dir_item()`, `btrfs_lookup_dir_index_item()`, `btrfs_search_dir_index_item()`, `btrfs_lookup_xattr()`, and name scan helper `btrfs_match_dir_item_name()`. `btrfs_delete_one_dir_name()` handles sub-item removal inside a packed item.
- Dependencies/integration/risks: depends on B-tree slot operations, extent-buffer accessors, crc32c hashing, and delayed-inode machinery for secondary directory indexes. Collision behavior is important: same hash can pack multiple names in one item, and `btrfs_check_dir_item_collision()` distinguishes “name exists” from “hash bucket too full to extend”. The delayed index path means directory mutation is split between immediate tree updates and deferred index maintenance.
