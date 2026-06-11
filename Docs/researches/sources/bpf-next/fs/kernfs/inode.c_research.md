# Research: sources/bpf-next/fs/kernfs/inode.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/kernfs/inode.c`
- Purpose: inode and extended-attribute support for kernfs nodes, including persistent per-node iattr storage and VFS inode initialization/refresh.
- Important symbols: `struct kernfs_iattrs` allocation via `__kernfs_iattrs()`; `__kernfs_setattr()` and `kernfs_setattr()` persist uid/gid/timestamps/mode into `kernfs_node`; `kernfs_refresh_inode()` copies persistent attrs back into live inodes; `kernfs_get_inode()` uses `iget_locked`; `kernfs_xattr_get/set()` wrap `simple_xattr*`; `kernfs_xattr_handlers[]` exposes trusted/security/user prefixes.
- Dependencies/configuration: guarded by `root->kernfs_iattr_rwsem`; uses `ram_aops`, `kernfs_dir_iops`, `kernfs_file_fops`, `kernfs_symlink_iops`, simple xattr helpers, and `KERNFS_ROOT_SUPPORT_USER_XATTR` to gate user xattrs.
- Integration role: decouples durable kernfs metadata from transient VFS inode objects, so the same `kernfs_node` can back refreshed or re-instantiated inodes across mounts/lookups.
- Risks: `kn->mode` is mutated directly under the iattr rwsem; user xattrs are accepted only when the root flag allows it; callers must respect the no-size-change limitation in `kernfs_iop_setattr()` and `__kernfs_setattr()`.
- Study notes: pair this with `mount.c` and `file.c` to see how `inode->i_private = kn` becomes the common lookup anchor; compare `kernfs_iattrs_noalloc()` vs allocating access to understand fast-path behavior.
