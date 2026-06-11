# Research: sources/bpf-next/block/blk-cgroup.c

Source group: `group-000961-0f53238e2814`
Grouped report: `Docs/researches/groups/group-000961-0f53238e2814_research.md`

## `sources/bpf-next/block/blk-cgroup.c`
- Purpose: main block-cgroup core implementation covering blkcg/queue association (`blkg`), policy registration and activation, per-cgroup I/O stats propagation, config parsing, throttling-delay infrastructure, and bio-to-blkg association.
- Important symbols/configuration: global `blkcg_root`, `blkcg_policy[]`, `blkcg_pol_mutex`, `blkcg_pol_register_mutex`, and the exported `io_cgrp_subsys`. Optional subsystems include `CONFIG_BLK_CGROUP_PUNT_BIO`, `CONFIG_CGROUP_WRITEBACK`, and debug stat printing via module param `blkcg_debug_stats`.
- Key logic: `blkg_alloc/create/lookup_create/destroy` manage the lifetime of queue-specific blkcg objects with RCU + percpu_ref. `__blkcg_rstat_flush` uses per-cpu lockless lists to flush only touched `blkg_iostat_set` instances instead of scanning all blkgs. `bio_associate_blkg*` binds bios to the closest live blkg, falling back up the hierarchy when a cgroup is dying.
- Policy integration: `blkcg_policy_register/unregister` manages per-policy slots and cgroup interface files; `blkcg_activate_policy/deactivate_policy` freeze queues and populate/remove per-blkg policy data across all existing blkgs.
- Throttling integration: delay is accumulated on `blkcg_gq` and later enforced on return to userspace via `blkcg_schedule_throttle` and `blkcg_maybe_throttle_current`, avoiding sleeping in arbitrary I/O paths.
- Risks: locking is complex and carefully layered across `queue_lock`, `blkcg->lock`, `blkcg_mutex`, RCU, percpu refs, and workqueues. Several paths intentionally drop locks and retry allocations or radix preload. Destruction is multi-stage and coupled to writeback lifetime; misuse of blkg refs or css online state would be catastrophic.
- Study notes: break the file into subsystems: blkg lifetime, stats flush, config parsing, policy activation, bio association, and throttling. The comments around root blkg setup, writeback-coupled destruction, and lockless stat lists are especially informative.
