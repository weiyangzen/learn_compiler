# Research: sources/bpf-next/drivers/gpu/drm/scheduler/sched_fence.c

Source group: `group-001803-cf4b390b7ee4`
Grouped report: `Docs/researches/groups/group-001803-cf4b390b7ee4_research.md`

## `sources/bpf-next/drivers/gpu/drm/scheduler/sched_fence.c`
Purpose: implementation of `drm_sched_fence`, the two-stage fence object used by the scheduler (`scheduled` and `finished`).

Important symbols/configuration: slab cache lifecycle via `drm_sched_fence_slab_init`/`_fini`; `drm_sched_fence_alloc`, `drm_sched_fence_init`, and `drm_sched_fence_free`; `drm_sched_fence_scheduled` and `drm_sched_fence_finished` signal the two fence stages; `drm_sched_fence_set_parent` and `drm_sched_fence_set_deadline_finished` propagate parent-fence linkage and deadlines; `to_drm_sched_fence` identifies whether a `dma_fence *` points at the `scheduled` or `finished` subobject.

Dependencies/integration: depends on `dma_fence` ops, RCU freeing, slab allocation, and `sched_internal.h`. Called from the scheduler main path when jobs are armed, scheduled, completed, or cleaned up.

Integration role: the fence pair gives the scheduler an internal execution milestone (`scheduled`) and an externally meaningful completion milestone (`finished`). Parent hardware fences are attached after submission so drivers can delegate to firmware or hardware completion signals.

Risks: lifetime/order rules are subtle. The code uses release/acquire ordering around `parent` to synchronize deadline propagation with parent installation. Cleanup differs depending on whether `drm_sched_job_arm()` has run, so callers must respect the documented “point of no return.” Misusing `drm_sched_fence_free` after initialization would violate the intended lifecycle.

Study notes: the paired-fence design is central to understanding later code in `sched_main.c`. Pay attention to why `scheduled` owns an extra reference to `finished` and why `finished.release` drops it.
