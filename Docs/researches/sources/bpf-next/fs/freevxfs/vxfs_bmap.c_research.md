# Research: sources/bpf-next/fs/freevxfs/vxfs_bmap.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_bmap.c`
- Purpose: translates VxFS logical file blocks to physical disk blocks for ext4-style and typed-extent inode organizations.
- Important symbols: `vxfs_bmap1()`, `vxfs_bmap_ext4()`, `vxfs_bmap_typed()`, recursive helper `vxfs_bmap_indir()`.
- Dependencies/integration: consumes `vxfs_inode_info` organization unions, superblock byte-order helpers, and buffer-cache reads via `sb_bread()`. `vxfs_subr.c` uses `vxfs_bmap1()` to implement `bread`/`getblk`.
- Risks: unsupported org types and unexpected typed records hit `BUG()` or warnings; `TYPED_DEV4` is detected but not supported; recursion depth in typed indirection is unbounded by this file; correctness depends on disk metadata sanity.
- Study notes: block mapping is read-only and defensive only to a point; zero return is the general “unmapped/error” signal, not a detailed errno.
