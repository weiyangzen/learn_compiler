# Research: sources/bpf-next/fs/posix_acl.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/posix_acl.c`
- Purpose: generic VFS POSIX ACL support: caching, validation, mode/ACL translation, permission checks, xattr conversion, and VFS set/get/remove ACL orchestration.
- Important symbols: cache API (`get_cached_acl()`, `set_cached_acl()`, `forget_*`), fetch path `__get_acl()`, ACL constructors/transforms (`posix_acl_alloc()`, `posix_acl_clone()`, `posix_acl_from_mode()`, `posix_acl_equiv_mode()`), permission path `posix_acl_permission()`, xattr bridges `posix_acl_from_xattr()` / `posix_acl_to_xattr()`, and VFS entrypoints `vfs_set_acl()`, `vfs_get_acl()`, `vfs_remove_acl()`.
- Configuration/semantics: honors `IS_POSIXACL(inode)`, filesystem hooks `get_acl`, `get_inode_acl`, `set_acl`, and idmapped mounts via `struct mnt_idmap`; default/access ACL types are split between `inode->i_acl` and `inode->i_default_acl`.
- Dependencies: ties together inode ops, user namespaces, idmapping helpers (`make_vfsuid`, `from_vfsuid`, etc.), xattr names/types, security hooks, fsnotify, delegation breaking, and i_version/ctime updates for simple in-memory ACL implementations.
- Integration role: this is the generic ACL layer most filesystems call into rather than reimplementing validation, chmod/create masking, or user/kernel xattr representation handling.
- Risks: cache races are intentionally managed via sentinel values and `cmpxchg`; mistakes here would cause stale ACLs or refcount bugs. Idmapped mount translation is another sensitive area: ACLs are cached in filesystem identity, not mount identity, so conversion points matter.
- Study notes: `__get_acl()` is the concurrency-heavy part worth tracing first. Then study the two mode-masking helpers (`posix_acl_create_masq()`, `__posix_acl_chmod_masq()`) because they explain how ACLs and inode mode bits stay consistent.
