# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sched_job.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sched_job.c`
- Purpose: lifetime management for scheduled GPU jobs and their fences.
- Important symbols: slab init/exit, `xe_sched_job_create()`, `xe_sched_job_destroy()`, `xe_sched_job_arm()`, `xe_sched_job_push()`, error injection via `xe_sched_job_set_error()`, snapshot helpers, and dependency helper.
- Dependencies/integration: ties together exec queues, DRM scheduler jobs, LRC seqno fences, PM refs, VM/TLB sequencing, user fences, and tracing.
- Risks: fence ownership is subtle. Jobs preallocate per-LRC fences/chain nodes, then arm them later; cleanup must handle partially initialized jobs. TLB flush decisions depend on VM state at arm time.
- Study notes: this file explains how multi-width/parallel jobs are represented and signaled.
