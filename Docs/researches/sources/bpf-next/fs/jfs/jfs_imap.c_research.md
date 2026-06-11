# Research: sources/bpf-next/fs/jfs/jfs_imap.c

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_imap.c`
- Purpose: manages inode allocation maps, inode allocation groups (IAGs), disk inode I/O, special inode handling, and synchronization of in-memory inode state back to on-disk dinodes.
- Important symbols: lifecycle `diMount`, `diUnmount`, `diSync`; inode I/O `diRead`, `diReadSpecial`, `diWrite`, `diWriteSpecial`; allocation/freeing `diAlloc`, `diFree`, `diAllocAG`, `diAllocAny`, `diAllocIno`, `diAllocExt`, `diAllocBit`, `diNewExt`, `diNewIAG`; metadata consistency helpers `diUpdatePMap`, `duplicateIXtree`, `copy_from_dinode`, `copy_to_dinode`.
- Locking/configuration: AG mutexes serialize per-AG lists; IAG pages are locked by buffer ownership; `rdwrlock` on the imap inode gates multi-IAG reads and global state changes; comments document strict ordering to avoid deadlocks.
- Dependencies: metapages, xtree, block allocator, transaction manager, quota, page cache helpers, dtree/xtree root layouts, and `check_dtroot()` when reading directory inodes from disk.
- Integration role: this is the bridge between VFS inodes and JFS disk inode storage, and it is also the allocator that `ialloc()` uses to obtain inode numbers plus inode-extents.
- Risks: many paths do “careful update” across multiple IAG pages and list heads, so partial updates are dangerous; inode extent freeing/creation interacts with transaction logging and duplicate secondary AIT maintenance; `diWrite()` must merge inline roots and inode core fields correctly based on inode type.
- Study notes: read `copy_from_dinode`/`copy_to_dinode` first to understand serialization boundaries, then study `diAlloc` and `diFree` to see how free inode/extents lists are maintained.
