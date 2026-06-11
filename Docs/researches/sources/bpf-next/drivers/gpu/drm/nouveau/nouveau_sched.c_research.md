# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_sched.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_sched.c`
Purpose: wraps `drm_gpu_scheduler` for nouveau jobs, including syncobj dependency import/export, ordered submission, timeout handling, and lifecycle tracking. Important symbols: `nouveau_job_init/submit/done/fini`, `nouveau_sched_init/create/destroy`, `nouveau_sched_ops`, `NOUVEAU_SCHED_JOB_TIMEOUT_MS`, and state transitions via `enum nouveau_job_state`. Dependencies/integration: ties `nouveau_job_ops` callbacks to DRM scheduler entities, `drm_syncobj`, `dma_fence`, and nouveau UVMM execution (`drm_gpuvm_exec`). Risks/study notes: submission holds `sched->mutex` to preserve queue order and avoid post-submit failure windows; cleanup paths are intricate and worth tracing for leak/double-free safety, especially around `out_sync` objects/chains and synchronous `job->sync` waits.
