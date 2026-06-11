# Research: sources/bpf-next/fs/jfs/jfs_inode.c

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_inode.c`
- Purpose: provides inode flag translation and new inode allocation.
- Important symbols: `jfs_set_inode_flags()` maps JFS on-disk flag bits to VFS inode flags; `ialloc()` creates a new inode, gets a disk inode via `diAlloc()`, inserts it into the inode cache, initializes quota, inherits parent flags, and seeds JFS-private metadata.
- Dependencies: VFS inode creation APIs, quota init/allocation, inode map allocator `diAlloc`, superblock generation counter `JFS_SBI(sb)->gengen`.
- Integration role: this is the front door for creating new JFS inodes before higher-level file/dir initialization fills in dtree/xtree contents.
- Risks: `ialloc()` only allocates/initializes the inode shell; directory-specific structures still need later initialization (`dtInitRoot` is elsewhere). Error unwinding spans inode cache insertion and quota setup.
- Study notes: the explicit reset of `next_index`, locks/ids, and flags here explains why later code must initialize directory/file-specific roots before first commit.
