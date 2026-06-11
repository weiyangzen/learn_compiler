# Research: sources/bpf-next/fs/orangefs/acl.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/acl.c`
- Purpose: OrangeFS POSIX ACL bridge using xattrs as backing storage.
- Important symbols: `orangefs_get_acl()`, `__orangefs_set_acl()`, `orangefs_set_acl()`.
- Dependencies: VFS ACL conversion helpers (`posix_acl_from_xattr`, `posix_acl_to_xattr`, `posix_acl_update_mode`, `set_cached_acl`) and OrangeFS xattr RPC helpers (`orangefs_inode_getxattr`, `orangefs_inode_setxattr`, `__orangefs_setattr_mode`).
- Integration role: plugs into inode ops so ACL reads/writes are translated to `system.posix_acl_*` xattrs and mode changes are synchronized when access ACLs can be represented in `i_mode`.
- Risks: `orangefs_get_acl()` allocates max xattr size instead of probing exact length; server `-ENOSYS` is treated as “no ACL” rather than hard failure; mode propagation after ACL changes depends on separate setattr RPC.
- Study notes: the key semantic detail is that access ACL updates may null out `acl` and instead require pushing a new mode to the server.
