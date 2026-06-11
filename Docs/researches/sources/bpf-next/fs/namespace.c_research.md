# Research: sources/bpf-next/fs/namespace.c

Source group: `group-003606-6b8247992597`
Grouped report: `Docs/researches/groups/group-003606-6b8247992597_research.md`

## `sources/bpf-next/fs/namespace.c`
- Purpose: core VFS mount namespace implementation. This visible slice covers mount object allocation/lifetime, mountpoint hashing, namespace attach/detach, legacy and new mount syscalls, propagation changes, idmapped mount attribute changes, namespace cloning, and mount reporting (`statmount`, `listmount`).
- Important symbols:
  - Global state: `namespace_sem`, `mount_lock` seqcount, mount/mountpoint hash tables, `mnt_id_xa`, `mnt_group_ida`, `event`, `sysctl_mount_max`.
  - Lifetime/helpers: `alloc_vfsmnt()`, `cleanup_mnt()`, `mntput()/mntget()`, `mnt_ns_release()`, `alloc_mnt_ns()`, `copy_mnt_ns()`.
  - Topology ops: `attach_mnt()`, `umount_tree()`, `copy_tree()`, `attach_recursive_mnt()`, `do_move_mount()`, `do_change_type()`, `path_pivot_root()`.
  - Syscall paths: `mount`, `umount`, `open_tree`, `fsmount`, `move_mount`, `mount_setattr`, `statmount`, `listmount`, `pivot_root`.
  - Attribute/idmap handling: `mount_kattr`, `build_mount_kattr()`, `do_mount_setattr()`, `can_idmap_mount()`.
- Dependencies/integration:
  - Deeply tied to VFS internals (`super_block`, `dentry`, `fs_context`, `filemap`-style path lookup, namespace/proc infrastructure, security hooks, fsnotify, user namespaces, pidfs/nsfs).
  - Exports common mount helpers used by filesystems and kernel subsystems: `mnt_want_write*`, `vfs_kern_mount`, `clone_private_mount`, `mount_subtree`, `kern_mount`, `kern_unmount`, propagation/status helpers.
  - Newer APIs (`open_tree`, `fsmount`, `mount_setattr`, `statmount`, `listmount`) coexist with legacy `mount(2)`/`umount(2)` plumbing.
- Risks:
  - Extremely lock- and barrier-sensitive: many paths rely on `namespace_sem`, `mount_lock`, RCU, and explicit `smp_*` ordering around writer hold bits and refcounts.
  - Failure cleanup is subtle, especially around anonymous namespaces, propagated mounts, delayed `mntput`, and `copy_tree()` rollback.
  - Permission logic spans mount namespace ownership, user namespaces, and capability checks; mistakes here would be security-critical.
  - Reporting interfaces intentionally tolerate some concurrent property races (`mnt_flags`, `mnt_idmap`) for performance.
- Study notes:
  - Read this as layered subsystems: mount object lifecycle, namespace tree mutation, user-visible syscalls, then reporting/introspection.
  - The anonymous-namespace path (`OPEN_TREE_CLONE`, detached copies, dissolve-on-fput) is a distinct design thread from ordinary mounted namespaces.
  - `statmount`/`listmount` are built around the namespace RB-tree keyed by `mnt_id_unique`, not the old 32-bit mount ID.
