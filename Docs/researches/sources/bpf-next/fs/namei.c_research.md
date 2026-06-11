# Research: sources/bpf-next/fs/namei.c

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/namei.c`
- Purpose: the VFS pathname lookup/open/create/remove/rename implementation, including RCU path walking, dcache lookup, permission checks, idmapped mount support, and many exported helpers/syscalls.
- Important subsystems/symbols:
  - Filename handling: `filename_init()`, `do_getname()`, `getname_flags()`, `putname()`.
  - Permission/idmap logic: `generic_permission()`, `inode_permission()`, `may_linkat()`, `may_create_in_sticky()`, `check_acl()`.
  - Path walking state machine: `struct nameidata`, `path_init()`, `link_path_walk()`, `walk_component()`, `step_into()`, `complete_walk()`, `try_to_unlazy()`.
  - Mount traversal: `follow_up()`, `follow_down()`, `handle_mounts()`, `traverse_mounts()`.
  - Open/create/remove/rename helpers: `lookup_open()`, `do_open()`, `vfs_create()`, `vfs_mkdir()`, `vfs_unlink()`, `vfs_link()`, `vfs_rename()`, plus syscall frontends.
  - Symlink/pagecache helpers: `vfs_readlink()`, `page_get_link()`, `page_symlink()`.
- Dependencies/integration:
  - Pulls in mount internals from `mount.h`, idmap helpers from `mnt_idmapping`, LSM hooks, dcache/inode APIs, ACL code, fsnotify, and many filesystem inode ops.
  - Filesystems like Minix plug into this through `inode_operations`, `file_system_type`, `get_link`, `create/mkdir/unlink/rename`, and `getattr`.
- Security/configuration:
  - Sysctls `protected_symlinks`, `protected_hardlinks`, `protected_fifos`, `protected_regular` enforce policy in sticky directories.
  - `CONFIG_FS_POSIX_ACL` and `CONFIG_DCACHE_WORD_ACCESS` materially change permission and pathname hashing behavior.
- Risks/complexity:
  - RCU/ref-walk transitions are seqcount-sensitive; failures commonly restart with `-ECHILD` or `-ESTALE`.
  - Many helpers rely on subtle locking contracts (`i_rwsem`, `s_vfs_rename_mutex`, mount seqlock) and dentry state invariants.
  - Idmapped mount correctness depends on filesystems actually honoring passed `idmap`; generic VFS code here assumes they do.
- Study notes:
  - `lookup_fast()` is the hot path; slow paths handle revalidation, parallel negative dentry allocation, and filesystem lookup hooks.
  - This file provides the generic `page_symlink` / `page_get_link` helpers that Minix symlinks use directly.
