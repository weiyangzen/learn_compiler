# Research: sources/bpf-next/fs/jffs2/jffs2_fs_i.h

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/jffs2_fs_i.h`
- Purpose: per-inode in-core JFFS2 extension structure.
- Important symbols/config: `struct jffs2_inode_info` with `sem`, `highest_version`, `fragtree`, `metadata`, `dents`, `target`, `inocache`, `flags`, `usercompr`, and embedded `vfs_inode`.
- Dependencies: rbtree, POSIX ACL, mutex, and forward-declared JFFS2 node/cache structures.
- Integration role: carries all filesystem-private inode state used by read/write/GC/build paths.
- Risks: multiple meanings for `metadata` depending on inode type; `target` is cached symlink payload and must stay coherent with metadata rewrites.
- Study notes: the private `sem` is explicitly separate from VFS inode locking to avoid GC deadlocks.
