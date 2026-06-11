# Research: sources/bpf-next/fs/ufs/ufs.h

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/ufs/ufs.h`
Purpose: Internal UFS interface header defining in-memory superblock/inode state, mount-flavour constants, debug macro, and cross-file function declarations.

Important symbols/configuration:
- `struct ufs_sb_info` stores runtime fs state: cached cylinder groups, flavour/error policy, delayed sync work, lock state.
- `struct ufs_inode_info` extends `struct inode` with on-disk block/symlink union, flags, synchronization, and lookup hinting.
- Mount/error constants:
  - `UFS_MOUNT_ONERROR_*`
  - `UFS_MOUNT_UFSTYPE_*`
- `UFSD()` debug macro is gated by `CONFIG_UFS_DEBUG`.
- Accessors: `UFS_SB()`, `UFS_I()`.
- Geometry helpers: `ufs_dtog()` and `ufs_dtogd()`.

Dependencies:
- Depends on on-disk types from `ufs_fs.h` and VFS types from included Linux headers.
- Declares interfaces implemented across `balloc.c`, `dir.c`, `file.c`, `ialloc.c`, `inode.c`, `super.c`.

Integration role:
- Central contract between UFS source files; all visible implementation files include it.

Risks:
- `ufs_inode_info.i_u1` layout differs for UFS1 vs UFS2; callers must branch on fs magic before interpreting it.
- `work_queued` is protected by `work_lock`; misuse elsewhere would race delayed sync scheduling.

Study notes:
- This header is the best entry point for understanding the subsystem’s internal object model.
- The function declarations map the rest of the UFS codebase into logical areas: allocation, directories, file ops, inode ops, superblock ops.
