# Research: sources/bpf-next/fs/afs/mntpt.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/mntpt.c`
- Purpose: handles AFS mountpoints and automount behavior for pseudo-directories and AFS special symlinks.
- Important symbols/configuration: `afs_mntpt_set_params()`, `afs_mntpt_do_automount()`, `afs_d_automount()`, expiry timer state `afs_vfsmounts` and `afs_mntpt_expiry_timeout`, inode/file ops for mountpoint inodes.
- Dependencies: VFS mount APIs, `fs_context`, symlink reading via `afs_get_link()`, cell lookup via `afs_lookup_cell()`, and global workqueue `afs_wq`.
- Integration role: converts mountpoint dentries into submount `fs_context` parameters, preserving source namespace/cell/volume semantics and scheduling mount expiry management.
- Risks: pseudo-dir naming conventions (`.` prefix, `root.cell`) and special-symlink parsing are strict; backup-volume cross-mounting is blocked; timer/workqueue cleanup depends on `super.c` calling `afs_mntpt_kill_timer()`.
- Study notes: this is the user-visible path from pathname traversal to nested AFS mounts; follow `afs_mntpt_set_params()` carefully.
