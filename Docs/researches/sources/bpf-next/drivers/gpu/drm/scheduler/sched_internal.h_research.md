# Research: sources/bpf-next/drivers/gpu/drm/scheduler/sched_internal.h

Source group: `group-001803-cf4b390b7ee4`
Grouped report: `Docs/researches/groups/group-001803-cf4b390b7ee4_research.md`

## `sources/bpf-next/drivers/gpu/drm/scheduler/sched_internal.h`
Purpose: private scheduler header for cross-file internals shared by `sched_main.c`, `sched_entity.c`, and `sched_fence.c`.

Important symbols/configuration: global policy declarations `drm_sched_policy`, `DRM_SCHED_POLICY_RR`, `DRM_SCHED_POLICY_FIFO`; internal function prototypes for wakeup, runqueue management, entity selection/pop, and fence helpers; inline queue helpers `drm_sched_entity_queue_pop`, `drm_sched_entity_queue_peek`, and readiness predicate `drm_sched_entity_is_ready`.

Dependencies/integration: wraps public DRM scheduler types with private helpers and exposes the shared SPSC-queue manipulation API inside the subsystem.

Risks: small file, but the inline helpers encode assumptions used throughout the scheduler. `drm_sched_entity_is_ready` deliberately treats a non-NULL `dependency` as blocking, so callers must maintain that field carefully.

Study notes: this is the best compact map of subsystem boundaries: if a symbol is here, it is part of the scheduler’s internal contract across compilation units.
