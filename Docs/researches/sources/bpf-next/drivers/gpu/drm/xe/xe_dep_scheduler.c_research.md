# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_dep_scheduler.c

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_dep_scheduler.c`
- Purpose: implements a generic Xe dependency scheduler on top of the DRM scheduler.
- Important symbols/configuration: private `struct xe_dep_scheduler`, backend ops `sched_ops`, constructor `xe_dep_scheduler_create()`, teardown `xe_dep_scheduler_fini()`, accessor `xe_dep_scheduler_entity()`.
- Dependencies: DRM scheduler init/entity APIs, workqueues, `xe_dep_job_types.h`, `xe_device_types.h`.
- Integration role: reusable scheduling primitive for deferred operations that need fence-based dependency ordering but are not tied to a normal GPU exec queue.
- Risks: exported scheduler fences require RCU-safe freeing, hence `kfree_rcu`; failure handling must unwind both scheduler and entity init correctly.
- Study notes: this is a wrapper, not a policy engine. Job semantics come entirely from caller-provided `xe_dep_job_ops`.
