# Research: sources/bpf-next/fs/ext4/acl.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext4/acl.c`
- Purpose and integration: ext4 POSIX ACL serialization/deserialization and VFS ACL hooks, implemented on top of xattrs and journaling.
- Important symbols/config: `ext4_acl_from_disk()` / `ext4_acl_to_disk()` convert between on-disk ACL entries and `struct posix_acl`; `ext4_get_acl()` reads ACL xattrs; `__ext4_set_acl()` writes them through `ext4_xattr_set_handle()`; `ext4_set_acl()` wraps journal credit calculation, transaction start/stop, retry-on-ENOSPC, and possible mode update via `posix_acl_update_mode()`; `ext4_init_acl()` initializes new inode ACLs.
- Risks and study notes: size/count validation is critical because the format is variable-length and tag-dependent. ACL writes are transactional and can mutate inode mode as well as xattrs, so callers must account for both metadata paths.
