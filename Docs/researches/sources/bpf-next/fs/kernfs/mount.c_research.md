# Research: sources/bpf-next/fs/kernfs/mount.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/kernfs/mount.c`
- Purpose: superblock, exportfs, and mount lifecycle implementation for kernfs instances.
- Important symbols: `kernfs_sops`; export helpers `kernfs_encode_fh()`, `kernfs_fh_to_dentry()`, `kernfs_get_parent_dentry()`; `kernfs_node_dentry()` resolves a `kernfs_node` to a dentry path; `kernfs_get_tree()` allocates `kernfs_super_info` and populates the superblock; `kernfs_kill_sb()` detaches the super from the root list.
- Dependencies/configuration: depends on `kernfs_xattr_handlers`, `kernfs_get_inode()`, root flags such as `KERNFS_ROOT_SUPPORT_EXPORTOP` and `KERNFS_ROOT_INVARIANT_PARENT`, plus UUID helpers and generic superblock utilities.
- Integration role: this is the mount-time glue between generic VFS superblock management and a particular `kernfs_root`; it also registers each live superblock in `root->supers` for later notification traversal in `file.c`.
- Risks: `kernfs_node_dentry()` assumes invariant parents for the fast ancestor walk; file-handle decoding accepts both `FILEID_KERNFS` and generic 32-bit pairs; failure paths must not leak `kernfs_super_info`.
- Study notes: connect `root->supers` here with `kernfs_notify_workfn()` in `file.c`; export support is optional and keyed off root flags rather than always enabled.
