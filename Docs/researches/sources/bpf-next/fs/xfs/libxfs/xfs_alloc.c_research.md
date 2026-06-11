# Research: sources/bpf-next/fs/xfs/libxfs/xfs_alloc.c

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_alloc.c`
- Purpose: core XFS free-space management. It handles AGFL management, free-space btree manipulation, extent allocation strategies, extent freeing, deferred free intents, AGF/AGFL verification, and exported allocation APIs.
- Important symbols/configuration:
  - Geometry helpers: `xfs_agfl_size`, `xfs_refc_block`, `xfs_prealloc_blocks`, `xfs_alloc_set_aside`, `xfs_alloc_ag_max_usable`, `xfs_alloc_min_freelist`, `xfs_alloc_longest_free_extent`.
  - Verification/buffer ops: `xfs_agfl_buf_ops`, `xfs_agf_buf_ops`, `xfs_validate_ag_length`, `xfs_agf_verify`, `xfs_agfl_verify`.
  - Free-space mutation: `xfs_alloc_fixup_trees`, `xfs_free_ag_extent`, `xfs_alloc_update_counters`, `xfs_alloc_get_freelist`, `xfs_alloc_put_freelist`.
  - Allocation entry points: `xfs_alloc_vextent_this_ag`, `xfs_alloc_vextent_start_ag`, `xfs_alloc_vextent_first_ag`, `xfs_alloc_vextent_exact_bno`, `xfs_alloc_vextent_near_bno`.
  - Deferred free/autoreap: `xfs_free_extent_later`, `xfs_alloc_schedule_autoreap`, `xfs_alloc_cancel_autoreap`, `xfs_alloc_commit_autoreap`.
- Dependencies: depends on AG state (`xfs_perag`), bnobt/cntbt cursors, reverse mapping, busy-extent tracking, transaction logging, health tracking, and AG reservations. Much of the code assumes AGF/AGFL buffers are held and uses pag shadow counters in parallel with on-disk state.
- Integration role: this is the center of XFS data-device space allocation. Higher layers pass `xfs_alloc_arg`; this file prepares the AG, enforces reservation/AGFL constraints, chooses an allocation strategy, updates btrees and counters, and records deferred cleanup when needed.
- Risks:
  - Correctness is split between on-disk AGF/AGFL and incore `pag` shadows; divergence is treated as corruption in debug builds.
  - Several allocation algorithms interact with busy extents and may retry or flush, so transaction/liveness assumptions matter.
  - AGFL reset logic intentionally leaks blocks to keep a damaged filesystem online; that is operationally safe-ish but not lossless.
  - Deadlock avoidance uses `t_highest_agno` and multi-pass trylock/blocking scans; wrong lock-order reasoning here would be severe.
- Study notes: start with `xfs_alloc_vextent_check_args -> xfs_alloc_vextent_prepare_ag -> one of xfs_alloc_ag_vextent_* -> xfs_alloc_vextent_finish`. Separately study `xfs_alloc_fix_freelist`, because AGFL maintenance is a prerequisite for most mutations and explains many space-availability checks.
