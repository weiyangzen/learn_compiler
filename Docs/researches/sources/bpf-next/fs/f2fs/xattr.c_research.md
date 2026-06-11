# Research: sources/bpf-next/fs/f2fs/xattr.c

Source group: `group-003582-35c72a477bd7`
Grouped report: `Docs/researches/groups/group-003582-35c72a477bd7_research.md`

## `sources/bpf-next/fs/f2fs/xattr.c`
Purpose: implements F2FS extended attribute handlers and storage. Xattrs can live partly inline in the inode and partly in a dedicated xattr node block; this file handles lookup, list, read, write, initialization, and recovery.

Important symbols/configuration:
- Handler frontends: `f2fs_xattr_user_handler`, `trusted`, `security`, and `advise`, plus `f2fs_xattr_handlers[]`.
- Storage helpers: `read_inline_xattr()`, `read_xattr_block()`, `read_all_xattrs()`, `write_all_xattrs()`, `lookup_all_xattrs()`.
- Search/walk logic: `__find_xattr()`, `__find_inline_xattr()`, `list_for_each_xattr`.
- Mutation path: `__f2fs_setxattr()` and `f2fs_setxattr()`; protected by `i_xattr_sem` and wrapped in `f2fs_lock_op()`.
- Cache: `inline_xattr_slab`, `f2fs_init_xattr_cache()`, `f2fs_destroy_xattr_cache()`.

Dependencies/integration role:
- Integrates with VFS xattr handlers, security hooks, POSIX ACL plumbing, quota init, inode dirtying, fsync/checkpoint policy, and F2FS node allocation/truncation.
- Verity and fscrypt rely on this file for `F2FS_XATTR_INDEX_VERITY` and `F2FS_XATTR_INDEX_ENCRYPTION` storage.

Risks:
- Xattr walking is boundary-sensitive; corruption checks are explicit and set `SBI_NEED_FSCK` plus `ERROR_CORRUPTED_XATTR`.
- Updates may allocate or remove an xattr node block, so NID allocation/failure paths matter.
- `__f2fs_setxattr()` has a recovery retry path (`f2fs_recover_xattr_data()`) when metadata is inconsistent; that is a notable resilience mechanism.
- Directory xattr updates affect checkpoint behavior (`SBI_NEED_CP` vs `XATTR_DIR_INO`) depending on fsync mode.

Study notes:
- Understand the combined layout: inline region first, optional external xattr block second, then a terminating zero entry.
- The “advise” xattr is special: it is really a mutable inode policy byte, not generic stored name/value data.
