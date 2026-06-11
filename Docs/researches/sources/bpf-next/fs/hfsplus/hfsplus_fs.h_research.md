# Research: sources/bpf-next/fs/hfsplus/hfsplus_fs.h

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/hfsplus_fs.h`
- Central internal HFS+ header: defines in-memory B-tree, bnode, superblock, inode, readdir/find state, mount flag bits, ioctl number, timestamp helpers, and the cross-file function prototypes that tie the filesystem together.
- Important symbols: `struct hfs_btree`, `struct hfs_bnode`, `struct hfsplus_sb_info`, `struct hfsplus_inode_info`; helpers/macros like `HFSPLUS_SB()`, `HFSPLUS_I()`, `HFSPLUS_IS_RSRC()`, `hfsplus_mark_inode_dirty()`, `hfsplus_min_io_size()`, and the compatibility aliases `hfs_* -> hfsplus_*`.
- Dependencies/integration: pulls in VFS/block/fs-context headers plus `hfsplus_raw.h`; every `.c` file here depends on its types, flag definitions, CNID-based routing, and exported prototypes.
- Risks/study notes: heavy lock/state coupling (`alloc_mutex`, `vh_mutex`, `tree_lock`, extent locks, spinlocks); several paths `BUG()` on unexpected CNIDs; inline offset/length guards in bnode access only log/correct rather than fail hard; timestamp conversion intentionally uses 32-bit wraparound semantics around `HFSPLUS_UTC_OFFSET`.
