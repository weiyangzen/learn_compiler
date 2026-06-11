# Research: sources/bpf-next/fs/xfs/xfs_fsops.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_fsops.c`
- Implements filesystem-wide operations: growfs data/log handling, reserved-block accounting, “going down” shutdown control, AG metadata reservation setup/teardown, and the core forced-shutdown reporter.
- Important flows are `xfs_growfs_data_private` for AG creation/extension/shrink preparation, `xfs_reserve_blocks` for reserve-pool resizing under `m_sb_lock`, and `xfs_do_force_shutdown` for one-time shutdown state transition plus log/health reporting. Dependencies include per-AG init/free, superblock transaction updates, log shutdown/force, health monitor reporting, and capability/mutex gating.
- Risks are high because these paths mutate global geometry/state: growfs has staged non-transactional header writes followed by transactional superblock commit, shrink support is still restricted, and reserve-pool math must tolerate concurrent free-counter drift. Study note: this file is the main control plane for whole-filesystem lifecycle transitions.
