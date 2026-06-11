# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rmap_btree.h

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rmap_btree.h`
- Purpose: exposes rmap btree block-layout macros and cursor/sizing/staging APIs, including in-memory rmap tree entry points.
- Important symbols: `XFS_RMAP_BLOCK_LEN`, `XFS_RMAP_{REC,KEY,HIGH_KEY,PTR}_ADDR`, `xfs_rmapbt_init_cursor`, `xfs_rmapbt_maxrecs`, `xfs_rmapbt_calc_reserves`, `xfs_rmapbt_mem_cursor`, `xfs_rmapbt_mem_init`.
- Dependencies: generic btree, transaction, mount, buffer, and in-memory tree types.
- Integration role: shared definition surface for kernel/userspace consumers of rmapbt layout and for code that builds staged or in-memory trees.
- Risks: the double-key node layout is part of the overlapping-btree ABI; address macros must stay consistent with structure packing.
- Study notes: this header makes the non-leaf format explicit: each pointer has paired low/high keys.
