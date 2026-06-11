# Research: sources/bpf-next/fs/btrfs/btrfs_inode.h

Source group: `group-003530-9531e93efc50`
Grouped report: `Docs/researches/groups/group-003530-9531e93efc50_research.md`

## `sources/bpf-next/fs/btrfs/btrfs_inode.h`
- Purpose: in-memory inode definition plus inline helpers for Btrfs-specific inode state, logging state, delalloc tracking, extent mapping, and metadata reservation.
- Important symbols: `struct btrfs_inode` embeds `struct btrfs_block_rsv block_rsv`, extent/IO trees, ordered-extents RB tree, delayed-iput linkage, and many counters protected by `inode->lock`. Runtime flags include `BTRFS_INODE_FREE_SPACE_INODE`, `BTRFS_INODE_NO_DELALLOC_FLUSH`, `BTRFS_INODE_NEEDS_FULL_SYNC`, `BTRFS_INODE_COW_WRITE_ERROR`, and `BTRFS_INODE_ROOT_STUB`.
- Dependencies: `block-rsv.h`, extent map / extent-io infrastructure, VFS inode state, fscrypt, tracepoints, and Btrfs tree/root types.
- Integration role for this subset: block-group code interacts with free-space inodes through this header (`BTRFS_I(inode)->generation`, `btrfs_is_free_space_inode()` semantics, free-space cache writeback helpers declared here). The embedded `block_rsv` is the per-inode metadata reservation hook used by write/truncate/delalloc paths.
- Main risks: many fields have narrow locking rules documented in comments; several unions change meaning by inode type; 32-bit builds carry a separate `objectid`; helpers like `btrfs_set_inode_full_sync()` combine flag changes with transaction/logging state and require specific caller-side locking.
- Study notes: for this work item, focus on the comments around `block_rsv`, `outstanding_extents`, `delalloc_bytes`, and the free-space-inode flag. The inline helpers `BTRFS_I`, `btrfs_ino()`, `btrfs_mod_outstanding_extents()`, and `btrfs_set_inode_full_sync()` show the expected access patterns.
