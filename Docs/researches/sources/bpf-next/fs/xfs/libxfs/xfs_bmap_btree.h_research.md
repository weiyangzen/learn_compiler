# Research: sources/bpf-next/fs/xfs/libxfs/xfs_bmap_btree.h

Source group: `group-003685-29732c5ee44e`
Grouped report: `Docs/researches/groups/group-003685-29732c5ee44e_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_bmap_btree.h`
Header for bmbt layout math, accessors, and external interfaces. It defines block/root sizing helpers, address calculation for records/keys/pointers in both in-core and on-disk root formats, and declarations for cursor/root/codec routines.

Important symbols/configuration:
- `XFS_BM_MAXLEVELS(mp, w)` exposes per-fork max btree depth computed at mount.
- Accessors: `xfs_bmbt_rec_addr`, `xfs_bmbt_key_addr`, `xfs_bmbt_ptr_addr`, `xfs_bmdr_rec_addr`, `xfs_bmdr_key_addr`, `xfs_bmdr_ptr_addr`, `xfs_bmap_broot_ptr_addr`.
- Size/layout helpers: `xfs_bmbt_block_len`, `xfs_bmap_broot_space_calc`, `xfs_bmap_broot_space`, `xfs_bmdr_space_calc`, `xfs_bmap_bmdr_space`.
- Interfaces for record codecs, cursor init, root conversion, root realloc, maxrecords/maxlevels, staged commit, and owner change.

Dependencies and integration:
- Encodes the layout contract shared by `xfs_bmap.c`, `xfs_bmap_btree.c`, and generic btree code.
- The inline address helpers are ABI-relevant in the sense that they define how packed bmbt structures are traversed in memory and on disk.

Risks and study notes:
- Layout helpers are low-level and easy to misuse; wrong `maxrecs`/size inputs will point into the wrong part of a root block.
- As in the `.c` file, `xfs_bmbt_key_addr` uses pointer-size arithmetic for key stepping, which deserves verification against the intended struct layout.
- This file is the quickest place to learn the physical structure of bmbt root vs. non-root blocks before diving into mutation code.
