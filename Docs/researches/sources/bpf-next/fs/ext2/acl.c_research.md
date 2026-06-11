# Research: sources/bpf-next/fs/ext2/acl.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/acl.c`
- Implements POSIX ACL serialization/deserialization and inode ACL get/set/init hooks for ext2 using xattrs as the storage backend.
- Important symbols: `ext2_acl_from_disk()`, `ext2_acl_to_disk()`, `ext2_get_acl()`, `ext2_set_acl()`, `ext2_init_acl()`, `__ext2_set_acl()`. On-disk ACL version is checked against `EXT2_ACL_VERSION`.
- Dependencies/integration: uses `ext2_xattr_get/set`, VFS POSIX ACL helpers (`posix_acl_alloc`, `posix_acl_update_mode`, `posix_acl_create`) and is wired into inode ops from `file.c`/`namei.c`.
- Risks/study notes: parsing is strict about entry size/layout and user/group ID conversion; default ACLs are only valid on directories; `ext2_set_acl()` may mutate mode bits after ACL normalization, so ACL and chmod paths are tightly coupled.
