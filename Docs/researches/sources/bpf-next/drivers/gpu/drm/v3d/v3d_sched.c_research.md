# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_sched.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_sched.c`
- Purpose: implements the V3D-side `drm_sched` backend for all queue types (`BIN`, `RENDER`, `TFU`, `CSD`, `CACHE_CLEAN`, `CPU`), plus per-queue job execution, timeout handling, stats accounting, and scheduler lifecycle.
- Important symbols: `to_*_job()` container helpers; `v3d_stats_alloc/release`, `v3d_job_start_stats`, `v3d_job_update_stats`; run callbacks such as `v3d_bin_job_run`, `v3d_render_job_run`, `v3d_tfu_job_run`, `v3d_csd_job_run`, `v3d_cpu_job_run`; timeout path `v3d_gpu_reset_for_timeout`; backend tables `v3d_*_sched_ops`; `v3d_sched_init/fini`.
- Dependencies/configuration: uses DRM scheduler/fence APIs, syncobjs, queue state in `struct v3d_dev`, MMIO register macros from `v3d_regs.h`, tracepoints from `v3d_trace.h`, perfmon helpers, BO CPU mappings, and `v3d_has_csd()` / V3D version checks.
- Integration role: this is the execution layer beneath the submit ioctls; jobs prepared in `v3d_submit.c` are armed here, hardware registers are programmed here, and completion/reset behavior feeds driver-visible fences, perfmon switching, and sysfs stats.
- Risks: many paths touch mapped BO memory directly with offsets from job arguments; timeout recovery stops and restarts all schedulers globally; several CPU-query helpers assume BO layout/count conventions established elsewhere; cache/perfmon switching correctness depends on queue serialization and reference handling.
- Study notes: CPU jobs are synchronous and return `NULL` fences; indirect CSD rewrites both dispatch cfg registers and optionally uniform data; CSD batch count has a version-specific off-by-one rule for V3D 7.1.6+; stats updates use seqcount plus `preempt_disable()` around paired client/global writes.
