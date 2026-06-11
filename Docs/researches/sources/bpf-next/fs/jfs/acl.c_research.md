# Research: sources/bpf-next/fs/jfs/acl.c

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/acl.c`
- Purpose: POSIX ACL support on top of JFS extended attributes. Key entry points are `jfs_get_acl()`, `jfs_set_acl()`, `jfs_init_acl()`, and internal `__jfs_set_acl()`, which convert between ACL objects and xattr payloads using `posix_acl_{from,to}_xattr`.
- Dependencies/integration/risk: depends on `__jfs_getxattr/__jfs_setxattr`, transaction APIs (`txBegin`, `txCommit`, `txEnd`), inode `commit_mutex`, and VFS ACL helpers like `posix_acl_update_mode`/`posix_acl_create`. Main risks are transaction/locking discipline and correct mode synchronization for access ACL updates.
