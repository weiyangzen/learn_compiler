# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gpu_scheduler.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gpu_scheduler.h`
Purpose: public scheduler wrapper API plus small inline convenience helpers. Important symbols: init/fini/start/stop APIs, message APIs, `xe_sched_stop()`, `xe_sched_tdr_queue_imm()`, `xe_sched_resubmit_jobs()`, `xe_sched_first_pending_job()`, `xe_sched_entity_init()`. Dependencies/integration: builds atop `xe_gpu_scheduler_types.h` and `xe_sched_job.h`; callers use it instead of raw DRM scheduler when backend message handling is needed. Risks/study notes: `xe_sched_resubmit_jobs()` conditionally restores replay state across pending jobs and reruns backend `run_job()` directly, so replay semantics depend on `restore_replay` flags on jobs.
