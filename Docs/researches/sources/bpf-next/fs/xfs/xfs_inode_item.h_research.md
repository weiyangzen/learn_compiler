# Research: sources/bpf-next/fs/xfs/xfs_inode_item.h

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_inode_item.h`
- Purpose: declares the in-memory inode log item structure and flush-abort helpers.
- Important symbols/config: `struct xfs_inode_log_item` stores the common log item, pointer back to the inode, per-transaction dirty flags, flush-state lock, logged-field bitsets, flush LSN, and commit/datasync sequence numbers; `xfs_inode_clean` is the fast predicate used widely in reclaim/flush code.
- Dependencies/integration/risks: this header captures the key logging state that bridges inode dirtying, CIL insertion, buffer flush, and fsync behavior. The split between `ili_dirty_flags`, `ili_fields`, and `ili_last_fields` is the main thing to internalize before reading the implementation.
