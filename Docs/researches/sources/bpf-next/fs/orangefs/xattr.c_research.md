# Research: sources/bpf-next/fs/orangefs/xattr.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/orangefs/xattr.c`
- Purpose: OrangeFS VFS xattr implementation, including get/set/remove/list and a small inode-local xattr cache.
- Important symbols: `orangefs_inode_getxattr()`, `orangefs_inode_setxattr()`, `orangefs_inode_removexattr()`, `orangefs_listxattr()`, `find_cached_xattr()`, default xattr handler table.
- Dependencies/integration: issues `GETXATTR`/`SETXATTR`/`REMOVEXATTR`/`LISTXATTR` service ops, uses `orangefs_inode->xattr_sem` and `xattr_cache`, integrates with VFS xattr handlers and namespace constants.
- Risks/study notes: negative caching is implemented with `length = -1`; `listxattr(size==0)` intentionally returns a rough upper bound, not an exact byte count; reserved-key filtering hides `system.pvfs2.*` names from listings; cache mutation under the read side of `xattr_sem` in `getxattr()` is worth close scrutiny for concurrency correctness.
