# Research: sources/bpf-next/fs/xfs/libxfs/xfs_trans_space.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_trans_space.h`
Purpose: defines geometry-based macros for worst-case block-space reservations for extent, rmap, RT rmap, directory, inode-allocation, and attribute operations.

Important symbols/configuration:
- RT-specific macros: `XFS_MAX_CONTIG_RTRMAPS_PER_BLOCK`, `XFS_RTRMAPADD_SPACE_RES`, `XFS_NRTRMAPADD_SPACE_RES`.
- Generic extent/rmap macros (`XFS_NEXTENTADD_SPACE_RES`, `XFS_NRMAPADD_SPACE_RES`, `XFS_SWAP_RMAP_SPACE_RES`) feed many reservation calculations.
- Directory/attribute reservation macros (`XFS_DAENTER_*`, `XFS_DIRENTER_SPACE_RES`, `XFS_DIRREMOVE_SPACE_RES`) encode worst-case split/join behavior.
- `XFS_IALLOC_SPACE_RES` folds in inode-chunk plus inobt/finobt shape changes.

Dependencies/integration:
- Used by `xfs_trans_space.c` and likely by higher-level operation code.
- Depends entirely on mount-cached maxima such as `m_rtrmap_mxr/mnr`, `m_rmap_maxlevels`, `m_dir_geo`, `M_IGEO(mp)`.

Risks:
- These are deliberately pessimistic macros; callers relying on exactness rather than safe upper bounds would misinterpret them.
- There is a compatibility note preserving historical `m_rmap_maxlevels` behavior for reflink.

Study notes:
- RT-group awareness appears here only through RT rmap space math; RT refcount space is handled in log reservation code instead.
