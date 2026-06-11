# Research: sources/bpf-next/fs/btrfs/inode-item.c

Source group: `group-003537-18c3c171bb6d`
Grouped report: `Docs/researches/groups/group-003537-18c3c171bb6d_research.md`

## `sources/bpf-next/fs/btrfs/inode-item.c`
- Purpose: inode-item and inode-ref manipulation for B-tree metadata, plus generic inode truncation logic. In this subset it directly supports free-space cache inode creation/truncation/removal.
- Important symbols: backref lookup helpers `btrfs_find_name_in_backref`, `btrfs_find_name_in_ext_backref`, `btrfs_lookup_inode_extref`; mutation helpers `btrfs_insert_inode_ref`, `btrfs_del_inode_ref`, `btrfs_insert_empty_inode`, `btrfs_lookup_inode`; truncate engine `btrfs_truncate_inode_items`.
- Dependencies/integration: operates on tree items through `btrfs_search_slot`, item extension/truncation/deletion, extent-buffer reads/writes, delayed-ref freeing, and transaction abort paths. `free-space-cache.c` uses `btrfs_insert_empty_inode` to create cache inodes and `btrfs_truncate_inode_items` to zero them.
- Risks/study notes: `btrfs_truncate_inode_items` mixes metadata deletion, optional extent-range clearing, delayed-ref pressure handling, and inline-vs-regular extent cases; it can return `-EAGAIN` or `BTRFS_NEED_TRUNCATE_BLOCK`, so callers must honor the contract. Extended inode refs are fallback when regular ref arrays overflow, guarded by the `EXTENDED_IREF` incompat bit.
