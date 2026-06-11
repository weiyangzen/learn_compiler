# Research: sources/bpf-next/fs/xfs/libxfs/xfs_group.h

Source group: `group-003689-63f531ee350c`
Grouped report: `Docs/researches/groups/group-003689-63f531ee350c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_group.h`
- Purpose: type definition and inline helpers for generic group geometry/reference handling.
- Important symbols/configuration: `struct xfs_group` fields for mount/type/number, passive and active refs, precomputed geometry (`xg_block_count`, `xg_min_gbno`), kernel-only state (`xg_busy_extents` or `xg_next_reset`, sickness fields, defer drain, hooks), mark helpers for xarray marks, and address conversion helpers like `xfs_group_start_fsb`, `xfs_gbno_to_fsb`, `xfs_gbno_to_daddr`, `xfs_fsb_to_gno`, `xfs_verify_gbno`, `xfs_verify_gbext`.
- Dependencies: assumes `m_groups[type]` carries `blocks`, `blklog`, `blkmask`, `start_fsb`, and `has_daddr_gaps`; uses `XFS_FSB_TO_BB` and overflow helpers.
- Integration role: supplies the common math layer used by allocators/verifiers to convert between group-relative block numbers, filesystem block numbers, and disk addresses for both AGs and RT groups.
- Risks: geometry fields must match mount setup exactly. The `has_daddr_gaps` branch changes physical mapping semantics for grouped address spaces, so bugs here affect all metadata IO. `xfs_verify_gbext` is the guard against zero-length and overflowed extents.
- Study notes: this header shows why `xfs_group` exists as a generalization over per-AG and RT-group code: one refcounted object model plus one conversion API.
