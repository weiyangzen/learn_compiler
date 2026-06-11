# Research: sources/bpf-next/include/drm/gpu_scheduler.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/gpu_scheduler.h`
Purpose: generic DRM GPU job scheduler for hardware/firmware rings. Important symbols: priorities, `drm_sched_entity`, `drm_sched_rq`, `drm_sched_fence`, `drm_sched_job`, `drm_sched_backend_ops`, `drm_gpu_scheduler`, `drm_sched_init_args`, and the large API for scheduler/job/entity lifecycle, dependencies, timeouts, reset handling, and pending-job iteration. Dependencies: dma fences/chains, xarray, workqueues, spsc queue, reservation objects, GEM objects, devices. Integration role: this is the core asynchronous execution framework many DRM GPU drivers build on, including dependency tracking, timeout recovery, fairness, and submission credits; risks are extensive: fence ownership rules (`run_job()` transfers a ref), scheduler stop/start/reset ordering, deprecated resubmission semantics, lockless entity fields, and correct dependency injection. Study notes: read the backend-op comments closely; they encode the real contract more than the prototypes do.
