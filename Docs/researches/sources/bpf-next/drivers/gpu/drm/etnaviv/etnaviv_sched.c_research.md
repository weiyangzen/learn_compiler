# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_sched.c

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_sched.c`
Purpose: DRM GPU scheduler backend for etnaviv. It arms jobs, allocates user-visible fence IDs, launches hardware submission, detects hangs, triggers core dumps/recovery, and frees completed jobs.
Important symbols/config: module params `job_hang_limit` and `hw_job_limit`; backend callbacks `etnaviv_sched_run_job`, `etnaviv_sched_timedout_job`, `etnaviv_sched_free_job`; `etnaviv_sched_push_job`, `etnaviv_sched_init/fini`. Timeout logic samples FE DMA address and, for 3D, current primitive ID from profiling registers to distinguish forward progress from true hangs.
Integration role: glue layer between `etnaviv_gem_submit` objects and `drm_gpu_scheduler`, with returned finished fences becoming both object-reservation fences and user fence handles. Risks/study notes: push order is serialized by `gpu->sched_lock` to preserve sched-fence/user-fence ordering; timeout recovery stops the scheduler, resets hardware, resubmits jobs, and restarts scheduling, so fence/state consistency is critical.
