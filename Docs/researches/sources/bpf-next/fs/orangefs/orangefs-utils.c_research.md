# Research: sources/bpf-next/fs/orangefs/orangefs-utils.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-utils.c`
- Purpose: OrangeFS VFS utility layer for mapping op types to `fs_id`, translating inode attrs/perms/types, syncing inode attrs via `GETATTR`/`SETATTR`, stale-inode detection, and protocol-error normalization.
- Important symbols: `fsid_of_op()`, `orangefs_inode_getattr()`, `orangefs_inode_setattr()`, `orangefs_inode_check_changed()`, `orangefs_normalize_to_errno()`, `ORANGEFS_util_translate_mode()`, helpers for flags/perms/type conversion.
- Dependencies/integration: consumes `struct orangefs_kernel_op_s` request/response layouts from protocol/dev headers; updates VFS inode fields and calls `service_operation()`, `op_alloc()`, `op_release()`, `write_inode_now()`.
- Risks/study notes: `fsid_of_op()` must be kept in sync with new op types or `ORANGEFS_FS_ID_NULL` leaks through; `orangefs_inode_getattr()` has lock/retry logic worth tracing carefully; regular-file block accounting looks suspicious (`i_blkbits = ffs(blksize)` and `i_blocks` formula appears off for 512-byte multiples); stale detection invalidates mismatched type/symlink target by making the inode bad.
