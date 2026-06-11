# Research: sources/bpf-next/fs/f2fs/acl.c

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/f2fs/acl.c`
- Purpose: F2FS POSIX ACL serialization, retrieval, mutation, inheritance, and mode synchronization.
- Important symbols: `f2fs_acl_size()` / `f2fs_acl_count()` define the on-disk packed format size rules; `f2fs_acl_from_disk()` and `f2fs_acl_to_disk()` convert between packed F2FS ACL blobs and `struct posix_acl`; `__f2fs_get_acl()` / `f2fs_get_acl()` and `__f2fs_set_acl()` / `f2fs_set_acl()` bridge ACLs to the xattr layer.
- Integration role: ACLs are stored as F2FS xattrs using `F2FS_XATTR_INDEX_POSIX_ACL_ACCESS` or `...DEFAULT`, via `f2fs_getxattr()` / `f2fs_setxattr()`. `f2fs_init_acl()` applies default ACL inheritance during inode creation and updates mode bits.
- Important behavior: `f2fs_acl_update_mode()` and `f2fs_acl_create_masq()` reconcile ACL contents with inode permission bits, including clearing `S_ISGID` when group privilege conditions are not met.
- Risks: strict packed-format validation is necessary; malformed sizes, versions, or tags return `-EINVAL`. Access ACL changes can transiently stage mode updates through `FI_ACL_MODE`, so correctness depends on caller sequencing.
- Study notes: the code is split cleanly into serialization, get/set plumbing, and inheritance helpers. Compare `f2fs_acl_create()` with generic POSIX ACL logic to see where filesystem-specific xattr I/O starts.
