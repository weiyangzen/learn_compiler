# Research: sources/bpf-next/fs/gfs2/xattr.c

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/xattr.c`
- Purpose: full GFS2 extended-attribute implementation, including lookup/list/get/set/remove, stuffed vs unstuffed storage, indirect EA blocks, ACL/security/trusted handlers, and EA fork deallocation.
- Important symbols/config: sizing helpers `ea_calc_size()/ea_check_size()`, scanners `ea_foreach*` and `gfs2_ea_find()`, data I/O `gfs2_iter_unstuffed()`, mutation pipeline `ea_alloc_blk()`, `ea_write()`, `ea_alloc_skeleton()`, `ea_init()`, `ea_set_*`, removal/dealloc helpers, and exported entry points `__gfs2_xattr_set()`, `gfs2_listxattr()`, `gfs2_ea_dealloc()`.
- Dependencies/integration/risk/study notes: depends on glocks, allocator/rgrp, transactions, quota, inode serialization, and superblock format version; risk comes from complex state transitions between stuffed/unstuffed/indirect layouts and multi-step cleanup after partial mutation; study around `ip->i_eattr` and `GFS2_DIF_EA_INDIRECT`.
