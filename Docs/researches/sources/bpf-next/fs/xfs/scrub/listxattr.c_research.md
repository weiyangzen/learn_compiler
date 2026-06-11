# Research: sources/bpf-next/fs/xfs/scrub/listxattr.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/listxattr.c`
- Purpose: generic iterator over all xattrs in an inode, supporting shortform, leaf, and node-format attr structures.
- Important symbols: format walkers `xchk_xattr_walk_sf`, `xchk_xattr_walk_leaf_entries`, `xchk_xattr_walk_leaf`, dabtree traversal helpers `xchk_xattr_find_leftmost_leaf`, `xchk_xattr_walk_node`, and public entry `xchk_xattr_walk`.
- Dependencies/integration: relies on attr fork layout helpers, attr leaf/node readers, `xdab_bitmap` loop detection, and the caller-supplied callbacks `xchk_xattr_fn` / `xchk_xattrleaf_fn`.
- Risks/study notes: node-format traversal explicitly detects revisits/loops and treats them as `-EFSCORRUPTED`. Callers must already hold the inode ILOCK and cannot expect restartable cursor semantics.
