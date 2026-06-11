# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rmap_btree.c

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rmap_btree.c`
- Purpose: implements the reverse-mapping btree backend, including AGFL-based block sourcing, overlapping-key geometry, verifiers, in-memory variant support, staged root commit, and reserve sizing.
- Important symbols: `xfs_rmapbt_ops`, `xfs_rmapbt_init_cursor`, `xfs_rmapbt_{alloc,free}_block`, `xfs_rmapbt_verify`, `xfs_rmapbt_compute_maxlevels`, `xfs_rmapbt_calc_reserves`, `xfs_rmapbt_mem_ops`, `xfs_rmapbt_mem_cursor`, `xfs_rmapbt_commit_staged_btree`.
- Key implementation points: ordering key is `[startblock, owner, offset-without-unwritten]`; the btree is marked `XFS_BTGEO_OVERLAPPING`, and non-leaf nodes store two keys per pointer (low/high interval bounds). On-disk blocks come from the AGFL, with reservation accounting via `xfs_ag_resv_*`.
- Dependencies: generic btree framework, AGFL alloc/free helpers, extent-busy tracking, AG reservation accounting, optional in-memory btree framework under `CONFIG_XFS_BTREE_IN_MEM`.
- Integration role: supplies the search/update substrate for `xfs_rmap.c` and also supports repair/scrub style in-memory rmap trees when configured.
- Risks: key comparison intentionally masks out unwritten state, so callers must not expect unwritten to participate in interval ordering; maxlevel computation changes when reflink is enabled because overlap can explode record count; AGFL coupling means freelist health is part of rmap update safety.
- Study notes: `ondisk_rec_offset_to_key`, `offset_keymask`, and the “2 keys per pointer” layout are the conceptual anchors; the comments around reflink maxlevel computation explain why rmapbt sizing differs from simpler btrees.
