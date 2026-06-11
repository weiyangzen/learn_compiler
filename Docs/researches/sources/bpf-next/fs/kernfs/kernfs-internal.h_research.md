# Research: sources/bpf-next/fs/kernfs/kernfs-internal.h

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/kernfs/kernfs-internal.h`
- Purpose: internal contract for kernfs implementation files, defining shared structs, helpers, and exported internal entrypoints.
- Important symbols: `struct kernfs_iattrs`, `struct kernfs_root`, `struct kernfs_super_info`; helper accessors like `kernfs_root()`, `kernfs_parent()`, `kernfs_dentry_node()`, and revision helpers for directory cache invalidation.
- Dependencies/configuration: pulls in locking, fs, xattr, fs_context, and public `linux/kernfs.h`; exposes external globals `kernfs_node_cache`, `kernfs_iattrs_cache`, and `kernfs_locks`.
- Integration role: centralizes locking assumptions (`kernfs_rwsem`, rename lock, RCU checks) and ties together inode/dir/file/symlink/mount code with shared prototypes.
- Risks: many helpers are only safe under specific lockdep/RCU conditions; `kernfs_root()` assumes parentless nodes are directories; misuse of `kernfs_parent()` outside documented protection would race rename/reparent.
- Study notes: this header is the best index for subsystem structure; read its helper comments before following call chains in the `.c` files.
