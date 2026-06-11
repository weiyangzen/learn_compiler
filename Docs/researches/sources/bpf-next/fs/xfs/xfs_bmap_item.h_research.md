# Research: sources/bpf-next/fs/xfs/xfs_bmap_item.h

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_bmap_item.h`
- Purpose: declarations and structure layouts for BUI/BUD log items and helpers.
- Important symbols: `XFS_BUI_MAX_FAST_EXTENTS`, `struct xfs_bui_log_item`, `struct xfs_bud_log_item`, `xfs_bui_log_space`, `xfs_bud_log_space`, `xfs_bmap_defer_add`.
- Dependencies: XFS log-format structures and deferred bmap intent type.
- Integration role: shared ABI between bmap defer code and log/recovery code.
- Risks: `XFS_BUI_MAX_FAST_EXTENTS` being fixed at 1 is a key assumption that many validations depend on.
- Study notes: comments frame BUI/BUD as analogous to other XFS intent/done pairs such as EFI/EFD.
