# Research: sources/bpf-next/fs/xfs/libxfs/xfs_types.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_types.h`
Purpose: defines XFS scalar types, null sentinels, block/inode size limits, fork identifiers, record structs, enums, and verifier prototypes.

Important symbols/configuration:
- RT-group-related scalar types: `xfs_rgblock_t`, `xfs_rgnumber_t`, `xfs_rtxnum_t`, `xfs_rtbxlen_t`, plus null constants like `NULLRGBLOCK` and `NULLRGNUMBER`.
- Filesystem-wide geometry constants include min/max block and sector sizes.
- Fork IDs (`XFS_DATA_FORK`, `XFS_ATTR_FORK`, `XFS_COW_FORK`) and core extent/rmap/refcount record structures are defined here.
- `enum xfs_group_type` adds `XG_TYPE_RTG` alongside `XG_TYPE_AG`.
- `enum xfs_free_counter` includes RT-specific counters `XC_FREE_RTEXTENTS` and zoned-only `XC_FREE_RTAVAILABLE`.

Dependencies/integration:
- This is foundational ABI/shared-type ground for the rest of the subset.
- RT-group support is reflected directly in public types and group/free-counter enums.

Risks:
- Changes here are extremely high impact because they alter shared kernel/libxfs type contracts.
- Free-counter semantics differ between zoned and non-zoned RT devices; the enum alone does not encode that nuance.

Study notes:
- `struct xfs_refcount_irec` and `struct xfs_rmap_irec` are the in-memory record formats consumed by RT refcount/rmap btrees too.
- `XG_TYPE_RTG` being a peer of `XG_TYPE_AG` explains why so much RT-group code is built on generic group helpers.
