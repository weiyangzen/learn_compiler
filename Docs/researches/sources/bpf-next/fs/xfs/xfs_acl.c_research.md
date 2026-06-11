# Research: sources/bpf-next/fs/xfs/xfs_acl.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_acl.c`
- Purpose: POSIX ACL serialization, xattr-backed storage, retrieval, update, and cache invalidation for XFS.
- Important symbols: `xfs_acl_from_disk` and `xfs_acl_to_disk` translate between on-disk `xfs_acl` and in-core `posix_acl`; `xfs_get_acl` fetches root attrs `SGI_ACL_FILE`/`SGI_ACL_DEFAULT`; `__xfs_set_acl` updates/removes attrs; `xfs_set_acl` handles mode synchronization; `xfs_forget_acl` invalidates cached ACLs on raw xattr changes.
- Dependencies: xattr/attr ops (`xfs_attr_get`, `xfs_attr_change`), Linux POSIX ACL helpers, inode cache helpers, XFS transaction APIs for mode updates.
- Integration role: bridges generic VFS ACL hooks to XFS root attribute storage.
- Risks: on-disk ACL validation is strict and corruption returns `-EFSCORRUPTED`; default ACLs are rejected for nondirectories; ACL xattr update and mode update are intentionally split, so mode changes happen only after successful attr mutation.
- Study notes: `xfs_set_acl`’s ordering is the important correctness detail; it avoids changing mode if xattr update fails with `ENOSPC`.
