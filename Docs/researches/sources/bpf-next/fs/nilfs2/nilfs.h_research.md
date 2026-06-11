# Research: sources/bpf-next/fs/nilfs2/nilfs.h

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/nilfs.h`
- Purpose: central internal header for the filesystem, defining NILFS inode state, transaction state, mount-time helper macros, and major cross-file prototypes.
- Important symbols: `struct nilfs_inode_info` extends VFS inode with bmap state, NILFS-specific flags/state, GC/shadow bookkeeping, dirty-list linkage, root pointer, and optional xattr semaphore.
- State/configuration: `NILFS_I_*` bits track dirty/queued/busy/collected/updated/sync/bmap states; `NILFS_I_TYPE_*` distinguishes normal, GC, btree-cache, and shadow inodes; `NILFS_SB_COMMIT*` controls one-vs-both superblock writes.
- Transaction API: `struct nilfs_transaction_info` lives in `current->journal_info`; helpers like `nilfs_set_transaction_flag()`, `nilfs_doing_gc()`, and `nilfs_doing_construction()` let code branch on current write context.
- Dependencies: Linux NILFS on-disk/API headers, `the_nilfs.h`, and `bmap.h`; almost every NILFS source file includes this header.
- Integration role: acts as the internal ABI between modules such as `segment.c`, `super.c`, `namei.c`, `sufile.c`, and page/buffer code.
- Risks: heavy use of `current->journal_info` makes nested transaction correctness critical; macros such as `NILFS_MDT_INODE`, `NILFS_VALID_INODE`, and `NILFS_PRIVATE_INODE` encode policy that many subsystems silently rely on.
- Study notes: this file is the best index for subsystem boundaries because it groups prototypes by source file (`dir.c`, `inode.c`, `super.c`, `gcinode.c`, `sysfs.c`).
