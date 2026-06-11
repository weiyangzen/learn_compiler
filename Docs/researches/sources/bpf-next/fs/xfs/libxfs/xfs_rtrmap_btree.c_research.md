# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rtrmap_btree.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtrmap_btree.c`
Purpose: implements the realtime reverse-mapping btree, which records ownership of realtime blocks and supports both on-disk inode-rooted and optional in-memory forms.

Important symbols/configuration:
- `xfs_rtrmapbt_ops` defines the on-disk inode-rooted overlapping btree with two keys per pointer, sickness mask `XFS_SICK_RG_RMAPBT`, and metafile block alloc/free.
- `xfs_rtrmapbt_mem_ops` under `CONFIG_XFS_BTREE_IN_MEM` provides a memory-only variant for transient rmap work.
- `xfs_rtrmapbt_init_cursor` and `xfs_rtrmapbt_mem_cursor` are the primary cursor constructors.
- `xfs_rtrmapbt_compute_maxlevels`, `xfs_rtrmapbt_calc_reserves`, `xfs_rtrmapbt_calc_size` derive geometry/reservation bounds.
- `xfs_iformat_rtrmap`, `xfs_iflush_rtrmap`, `xfs_rtrmapbt_from_disk`, `xfs_rtrmapbt_to_disk` handle root conversion.
- `xfs_rtrmapbt_init_rtsb` seeds ownership of the RT superblock area; `xfs_rtrmap_highest_rgbno` queries the highest tracked group block.

Dependencies/integration:
- Depends on generic rmap encoding rules (`xfs_rmap_irec_offset_pack`, special treatment of unwritten flag and non-inode owners).
- Feature gating differs by context: verifiers require `xfs_has_rmapbt`, while maxlevel logic handles reflink specially because sharing can explode record count.
- Cursor/group linkage mirrors other RT metadata btrees via `rtg_rmap(rtg)` and `xfs_group_hold`.

Risks:
- Key comparisons intentionally ignore `UNWRITTEN` in keyspace ordering; callers must understand that written status is an attribute, not part of search identity.
- `compute_maxlevels` has separate reflink and non-reflink paths; reservation math changes significantly when theoretical ownership multiplicity becomes unbounded.
- Root reallocation has the same pointer-move fragility as RT refcountbt.

Study notes:
- This is the ownership index for RT blocks; RT refcountbt tracks sharing multiplicity, while RT rmapbt tracks who owns what.
- The in-memory btree support is notable because it relaxes on-disk feature requirements while retaining verifier discipline.
