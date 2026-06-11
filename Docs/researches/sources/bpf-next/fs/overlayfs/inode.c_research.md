# Research: sources/bpf-next/fs/overlayfs/inode.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/overlayfs/inode.c`
- Purpose: overlayfs inode-level behavior: setattr/getattr/permission/link/ACL/fileattr handling, inode-number mapping, inode cache lookup/creation, and overlay nlink accounting.
- Important symbols: `ovl_setattr()`, `ovl_getattr()`, `ovl_permission()`, `ovl_get_acl_path()/do_ovl_get_acl()`, `ovl_set_acl()`, `ovl_fileattr_get()/set()`, `ovl_map_dev_ino()`, `ovl_map_ino()`, `ovl_set_nlink_upper()/lower()`, `ovl_get_nlink()`, `ovl_get_inode()`.
- Dependencies/integration: bridges overlay-visible inode state with real upper/lower dentries, fileattr/xattr helpers, ACL/security hooks, copy-up, and xino/index configuration.
- Risks/study notes: inode identity is intentionally complex: samefs/xino/index/origin state all affect `st_dev`/`st_ino` stability; indexed hardlink accounting is stored in xattrs with `U±n` / `L±n` formats; inode cache keys may use upper or lower real inode depending on copy-up/index rules, and `ovl_verify_inode()` is the main stale-alias guard.
