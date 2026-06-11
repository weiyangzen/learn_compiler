# Research: sources/bpf-next/drivers/gpu/drm/scheduler/sched_main.c

Source group: `group-001803-cf4b390b7ee4`
Grouped report: `Docs/researches/groups/group-001803-cf4b390b7ee4_research.md`

## `sources/bpf-next/drivers/gpu/drm/scheduler/sched_main.c`
Purpose: core DRM GPU scheduler implementation: runqueue selection, flow control, worker-thread orchestration, timeout handling, job lifecycle, and scheduler init/fini.

Important symbols/configuration: module parameter `drm_sched_policy`; credit accounting via `drm_sched_available_credits` and `drm_sched_can_queue`; runqueue helpers `drm_sched_rq_*`; entity selection paths `drm_sched_rq_select_entity_rr` and `_fifo`; worker entry points `drm_sched_run_job_work` and `drm_sched_free_job_work`; timeout/recovery functions `drm_sched_tdr_queue_imm`, `drm_sched_fault`, `drm_sched_suspend_timeout`, `drm_sched_resume_timeout`, `drm_sched_stop`, `drm_sched_start`, and deprecated `drm_sched_resubmit_jobs`; job APIs `drm_sched_job_init`, `arm`, dependency adders, and `cleanup`; lifecycle APIs `drm_sched_init`, `drm_sched_fini`, `drm_sched_wqueue_stop/start`, and `drm_sched_job_is_signaled`.

Dependencies/integration: depends on public DRM scheduler types, GEM reservation/syncobj APIs, `dma_fence`, workqueues, waitqueues, tracepoints, and the entity/fence internals. Drivers plug in behavior through `drm_sched_backend_ops` callbacks such as `run_job`, `free_job`, `timedout_job`, and `cancel_job`.

Integration role: this is the scheduling engine. It picks ready entities from priority runqueues, enforces credit limits, moves jobs to the pending list, arms timeout detection, tracks completion via hardware/software fences, and provides reset-recovery control flow.

Risks: this is highly concurrent state-machine code. Credit accounting must stay balanced across normal completion, timeout stop/start, and cancellation paths; the runqueue policy split means FIFO mode also depends on rb-tree ordering maintained by entity code; `drm_sched_job_init` contains an error path that logs through `job->sched->dev` before `job->sched` is initialized, which looks fragile in isolation; `drm_sched_resubmit_jobs` is explicitly deprecated and documented as architecturally problematic. Timeout recovery also relies on drivers following the documented `timedout_job` contract correctly.

Study notes: read the file in three passes: submission path (`job_init/arm/push` to `run_job_work`), completion path (`job_done` and free worker), then recovery path (`timedout`, `stop`, `start`). The top-of-file docs are unusually useful and match the implementation closely.
