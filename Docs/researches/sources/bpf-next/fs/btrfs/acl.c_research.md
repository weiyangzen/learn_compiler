# Research: sources/bpf-next/fs/btrfs/acl.c

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/btrfs/acl.c`
- Purpose: bridges Btrfs xattr storage with the VFS POSIX ACL API.
- Key flow: `btrfs_get_acl()` maps ACL type to xattr name, fetches raw xattr via `btrfs_getxattr()`, and decodes with `posix_acl_from_xattr()`. `__btrfs_set_acl()` encodes ACLs with `posix_acl_to_xattr()`, uses a NOFS allocation scope while a transaction may be held, writes through `btrfs_setxattr`/`btrfs_setxattr_trans`, and updates the inode ACL cache; `btrfs_set_acl()` also applies `posix_acl_update_mode()`.
- Integration/risk notes: depends on `xattr.c`, transaction handling, and VFS ACL helpers. Edge cases worth studying are `rcu` rejection (`-ECHILD`), default ACLs only on directories, and mode rollback if ACL write fails after `posix_acl_update_mode()` changed `inode->i_mode`.
