# Research: sources/bpf-next/fs/xfs/libxfs/xfs_ag_resv.c

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_ag_resv.c`
- Purpose: per-AG metadata reservation accounting, mainly to prevent AG-local metadata growth from failing in nearly full AGs.
- Important symbols: `xfs_ag_resv_critical` reports low-reserve conditions; `xfs_ag_resv_needed` returns blocks still unavailable to general allocation; `xfs_ag_resv_init` computes and installs metadata/rmapbt reserves; `xfs_ag_resv_alloc_extent` and `xfs_ag_resv_free_extent` update reserve and superblock accounting as blocks are consumed or returned.
- Dependencies: relies on `xfs_refcountbt_calc_reserves`, `xfs_finobt_calc_reserves`, `xfs_rmapbt_calc_reserves`, global free-space accounting (`xfs_dec_fdblocks`, `xfs_add_fdblocks`, `xfs_trans_mod_sb`), and per-AG cached counters.
- Integration role: this is the policy layer behind `enum xfs_ag_resv_type`. Allocation code queries `xfs_ag_resv_needed` to limit usable space and calls alloc/free hooks to keep reserve state consistent.
- Risks: reserve accounting intentionally differs between metadata and rmapbt because rmapbt blocks live in free space; incorrect hidden-space math would desynchronize `fdblocks`. The fallback path that disables finobt reservation support (`m_finobt_nores`) is compatibility-oriented but explicitly admits degraded behavior.
- Study notes: read comments at the top carefully; they explain why AGFL reserves are insufficient and why reflink/refcountbt forced this design.
