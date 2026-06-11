# Research: sources/bpf-next/fs/xfs/libxfs/xfs_trans_resv.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_trans_resv.c`
Purpose: computes per-transaction log reservation sizes and log counts for most XFS operations, including RT-group-aware and reflink-aware cases.

Important symbols/configuration:
- Core building blocks: `xfs_calc_buf_res`, `xfs_calc_inode_res`, `xfs_allocfree_block_count`, `xfs_rtalloc_block_count`, `xfs_refcountbt_block_count`, `xfs_rtrefcountbt_block_count`.
- High-level reservation calculators cover writes, truncates, namespace ops, growfs, attrs, ifree/icreate, quota ops, RT growfs, and atomic writes.
- RT-specific pieces include `xfs_calc_finish_rt_efi_reservation`, `xfs_calc_finish_rt_rui_reservation`, `xfs_calc_finish_rt_cui_reservation`, and use of `m_rtrmap_maxlevels` / `m_rtrefc_maxlevels`.
- `xfs_trans_resv_calc` populates `struct xfs_trans_resv` at mount time.
- Atomic write support is isolated in `xfs_calc_atomic_write_*`.

Dependencies/integration:
- Reservation math depends on mount geometry caches from `xfs_sb_mount_common`, especially btree maxlevels and record counts.
- Reflink, rmapbt, RT rmapbt, RT reflink, parent pointers, v3 inodes, and realtime support all alter reservation size or logcount.
- Namespace reservation helpers consume attr reservation sizes because parent pointers are implemented as xattrs.

Risks:
- Reservation math intentionally preserves historical sizing behavior in some reflink cases; changing maxlevels or formulas can affect minimum-log-size compatibility.
- RT allocation reservation takes the max of bitmap/summary work vs RT rmapbt split work, so underestimating `m_rtrmap_maxlevels` is dangerous.
- Comments note known underestimation around deferred free across many AGs; this is design debt, not a local bug.

Study notes:
- This file is policy-heavy rather than algorithmically complex: it codifies “worst case metadata touched” per transaction family.
- RT groups materially affect both block reservations and separate deferred intent completion paths.
