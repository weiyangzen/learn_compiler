# Research: sources/bpf-next/fs/xfs/xfs_acl.h

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_acl.h`
- Purpose: ACL feature declarations and no-op fallbacks when POSIX ACL support is disabled.
- Important symbols: `xfs_get_acl`, `xfs_set_acl`, `__xfs_set_acl`, `xfs_forget_acl`; under `!CONFIG_XFS_POSIX_ACL`, exported operations become `NULL` or trivial inline stubs.
- Dependencies: `CONFIG_XFS_POSIX_ACL`.
- Integration role: allows VFS operation tables to compile conditionally without pervasive `#ifdef`s.
- Risks: the `NULL` macro definitions mean call sites must be prepared to install null function pointers, not invoke them blindly.
- Study notes: the split between `xfs_set_acl` and `__xfs_set_acl` mirrors VFS-facing logic vs raw attr mutation.
