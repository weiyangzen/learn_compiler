# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_submitqueue.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_submitqueue.c`
- Purpose: create/manage userspace submitqueues and per-file scheduling entities, plus sysprof state tracking.
- Important symbols: `msm_context_set_sysprof()` updates runtime PM and `gpu->sysprof_active` refcounts based on userspace sysprof mode; `get_sched_entity()` lazily creates one DRM scheduler entity per `(ring, priority, drm_file)` combination.
- Queue lifecycle: `msm_submitqueue_create()` validates flags/priority, creates either a normal queue or a dedicated VM_BIND queue with its own entity, initializes `fence_idr` and locking, and links it into `ctx->submitqueues`; `msm_submitqueue_close()` flushes VM_BIND entities, unlinks queues, and closes the VM.
- Query/remove: `msm_submitqueue_query()` currently supports only `MSM_SUBMITQUEUE_PARAM_FAULTS`; `msm_submitqueue_remove()` forbids deleting default queue `id==0`.
- Integration role: userspace-visible queue abstraction used by submit and VM_BIND ioctls for ordering, prioritization, and fault tracking.
- Risks/study notes: queue creation has special cases around preemption and VM_BIND; context teardown assumes no more user ioctls will arrive and therefore skips heavy locking in `msm_submitqueue_close()`.
