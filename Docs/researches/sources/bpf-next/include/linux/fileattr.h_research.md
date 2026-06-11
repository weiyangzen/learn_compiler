# Research: sources/bpf-next/include/linux/fileattr.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fileattr.h`
- Purpose: VFS-normalized interface for miscellaneous inode flags and XFS-style extended attributes.
- Important symbols: flag masks (`FS_COMMON_FL`, `FS_XFLAGS_MASK`, etc.), `struct file_kattr`, `fileattr_has_fsx()`, VFS/ioctl helpers like `vfs_fileattr_get/set()` and `ioctl_fsgetxattr/fssetxattr`.
- Dependencies/integration: meant to reconcile ext-family `FS_IOC_{GET,SET}FLAGS` and XFS `fsxattr` semantics in one internal representation.
- Risks/study notes: `flags_valid` and `fsx_valid` are selectors, so callers must not treat all fields as populated. `fileattr_has_fsx()` shows exactly which extended fields exceed plain `flags` expressiveness.
