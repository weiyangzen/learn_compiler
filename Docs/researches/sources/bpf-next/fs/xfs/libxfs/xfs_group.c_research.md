# Research: sources/bpf-next/fs/xfs/libxfs/xfs_group.c

Source group: `group-003689-63f531ee350c`
Grouped report: `Docs/researches/groups/group-003689-63f531ee350c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_group.c`
- Purpose: reference-management and lookup layer for generic XFS “groups” stored in per-type xarrays. The abstraction supports both passive refs (`xg_ref`) and active refs (`xg_active_ref`) with online/offline semantics.
- Important symbols/configuration: `xfs_group_get/hold/put` for passive refs, `xfs_group_grab/rele` for active refs, iteration helpers `xfs_group_next_range` and `xfs_group_grab_next_mark`, lifecycle helpers `xfs_group_insert/free`, and `xfs_group_get_by_fsb`.
- Dependencies: uses `struct xfs_mount::m_groups[type].xa`, RCU, xarray APIs, atomic counters, tracing hooks, `xfs_defer_drain_*`, optional busy-extent tracking, and `xfs_fsb_to_gno` from `xfs_group.h`.
- Integration role: common infrastructure for per-AG and realtime-group objects. Callers walking metadata trees or maintaining cached per-group state depend on active refs to reject offlined/shrinking groups while allowing passive cached ownership.
- Risks: correctness hinges on passive vs active ref discipline. `xfs_group_free` assumes xarray removal plus zero passive refs before teardown; misuse can produce use-after-free or leaked active refs. `xfs_group_grab_next_mark` can lose a candidate if `atomic_inc_not_zero` fails after `xa_find`, so callers must tolerate `NULL`.
- Study notes: the mount owns one active reference while the group is online. Freeing drains deferred intents and optional busy extent state before dropping that final active ref and deferring memory free via RCU.
