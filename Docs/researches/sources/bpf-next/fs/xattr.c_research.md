# Research: sources/bpf-next/fs/xattr.c

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xattr.c`
- Purpose: VFS-level extended attribute core. It resolves namespace handlers, enforces common permission rules, routes get/set/list/remove operations to filesystem handlers or LSM hooks, and exposes the user-visible xattr syscalls.
- Important symbols: `xattr_resolve_name` maps an attribute name to a `struct xattr_handler`; `xattr_permission` centralizes namespace-specific access checks; `vfs_setxattr` / `vfs_getxattr` / `vfs_listxattr` / `vfs_removexattr` are the main VFS entry points; `simple_xattr_*` provides an in-memory xattr store backed by `rhashtable`; `simple_xattr_set_limited` adds per-inode user.* quotas.
- Dependencies: heavy coupling to VFS (`inode`, `dentry`, `mnt_idmap`, `inode_permission`), LSM hooks (`security_inode_*`), delegation handling (`try_break_deleg`, `break_deleg_wait`), fsnotify, POSIX ACL helpers, and `rhashtable`/RCU for the simple-xattr implementation.
- Integration role: filesystems plug in via `s_xattr` handler arrays and inode `IOP_XATTR`; security.* reads/writes can bypass filesystem handlers through LSM fallback paths; syscalls funnel through filename/fd/path wrappers into the shared VFS helpers.
- Risks: namespace rules are intentionally asymmetric and easy to misuse; `security.*` has dual dispatch paths; delegation retry paths and mount idmap checks are correctness-critical; simple-xattr writes rely on caller-side serialization while reads are RCU-based, so misuse outside the documented locking model would corrupt state.
- Study notes: follow the path `SYSCALL_DEFINE* -> path_*xattrat -> file/filename_*xattr -> do_*xattr -> vfs_*xattr`; separately study the `simple_xattr_*` family as the generic in-memory backend many simple filesystems can reuse.
