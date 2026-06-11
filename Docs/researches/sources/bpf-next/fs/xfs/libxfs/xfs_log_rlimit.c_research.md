# Research: sources/bpf-next/fs/xfs/libxfs/xfs_log_rlimit.c

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_log_rlimit.c`
Purpose: computes transaction reservation maxima and minimum valid log size, with compatibility-preserving adjustments for older feature sets.

Important symbols/configuration:
- `xfs_want_minlogsize_fixes`: enables corrected math only for v5 filesystems with parent pointers.
- `xfs_log_calc_max_attrsetm_res`: estimates worst-case logged local xattr set size.
- `xfs_log_calc_trans_resv_for_minlogblocks`: derives alternate reservation tables for min-log-size calculation, including legacy reflink/rmap behaviors.
- `xfs_log_get_max_trans_res`: scans reservation table to find largest effective transaction.
- `xfs_log_calc_minimum_size`: final minimum log blocks calculation, including stripe-unit padding logic and `XFS_MIN_LOG_FACTOR`.

Dependencies:
- Uses transaction reservation tables, dir/attr geometry, bmap/reflink/rmap feature flags, and log stripe unit settings.

Integration role:
- Shared sizing policy used by mkfs and mount-time log validation.
- Encodes forward/backward compatibility rules so newer mkfs output still mounts on older kernels.

Risks:
- This file deliberately preserves historical overestimates for old feature combinations; “fixing” it unconditionally would create compatibility regressions.
- Temporary mutation of `mp->m_rmap_maxlevels` inside calculation must always be restored.

Study notes:
- The parent-pointer feature bit is being used as a compatibility epoch marker for corrected min-log-size math.
- Good file for understanding why reservation math and on-disk compatibility are tightly coupled.
