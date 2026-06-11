# Research: sources/bpf-next/drivers/md/dm-vdo/logical-zone.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/logical-zone.c`
- Purpose: manages logical-zone state: per-zone thread affinity, per-LBN operation tracking, flush-generation bookkeeping, drain/resume, and allocation-zone rotation.
- Important symbols/config:
  - Zone init/construction: `initialize_zone`, `vdo_make_logical_zones`, `vdo_free_logical_zones`.
  - Drain/resume: `check_for_drain_complete`, `drain_logical_zone`, `vdo_drain_logical_zones`, `resume_logical_zone`, `vdo_resume_logical_zones`.
  - Flush generation: `update_oldest_active_generation`, `vdo_increment_logical_zone_flush_generation`, `vdo_acquire_flush_generation_lock`, `vdo_release_flush_generation_lock`, `attempt_generation_complete_notification`, `notify_flusher`.
  - Allocation-zone selection: `vdo_get_next_allocation_zone`.
- Dependencies/integration:
  - Uses `int_map` for `lbn_operations`.
  - Hooks into admin/action-manager framework, flusher, data-vio lifecycle, block map zones, and physical zones.
- Risks:
  - Many invariants rely on correct execution on the zone’s thread; `assert_on_zone_thread()` is debug-only.
  - Flush completion notification is asynchronous across flusher and logical-zone threads; stale ordering bugs would be hard to diagnose.
- Study notes:
  - `oldest_active_generation` is written on the logical-zone thread but intentionally read cross-thread.
  - Allocation-zone choice rotates after `ALLOCATIONS_PER_ZONE` allocations, not per I/O.
