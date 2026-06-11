# Research: sources/bpf-next/fs/file_attr.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/file_attr.c`
- Purpose: generic VFS layer for file attribute get/set operations, legacy ioctls (`FS_IOC_{GET,SET}FLAGS`, `FS_IOC_{FSGETXATTR,FSSETXATTR}`), and new `file_getattr`/`file_setattr` syscalls.
- Important symbols: `fileattr_fill_xflags()`, `fileattr_fill_flags()`, `vfs_fileattr_get()`, `vfs_fileattr_set()`, `fileattr_set_prepare()`, `copy_fsxattr_to_user()`, `file_attr_to_fileattr()`.
- Dependencies/integration: dispatches to inode ops `fileattr_get`/`fileattr_set`, LSM hooks, fscrypt policy checks, idmapped mounts, quota/project-id validation, fsnotify xattr notifications, and generic `copy_struct_{to,from}_user()` extensibility.
- Risks: semantic split between `flags` and `fsx_xflags` is subtle; namespace restrictions forbid project quota state changes outside `init_user_ns`; attribute validity depends on inode type (`REG`, `DIR`) and read-only xflag masking.
- Study notes: `vfs_fileattr_set()` first fetches current attributes to fill unspecified fields, then validates cross-field combinations under inode lock, making filesystem callbacks receive a normalized full state rather than only deltas.
