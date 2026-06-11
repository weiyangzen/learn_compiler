# Research: sources/bpf-next/drivers/gpu/drm/scheduler/gpu_scheduler_trace.h

Source group: `group-001803-cf4b390b7ee4`
Grouped report: `Docs/researches/groups/group-001803-cf4b390b7ee4_research.md`

## `sources/bpf-next/drivers/gpu/drm/scheduler/gpu_scheduler_trace.h`
Purpose: tracepoint definitions for the DRM GPU scheduler, with several events treated as stable userspace trace uAPI.

Important symbols/configuration: `TRACE_SYSTEM gpu_scheduler`; `DECLARE_EVENT_CLASS(drm_sched_job)` captures shared fields for queue/run events; `DEFINE_EVENT` instantiates `drm_sched_job_queue` and `drm_sched_job_run`; separate `TRACE_EVENT`s define `drm_sched_job_done`, `drm_sched_job_add_dep`, and `drm_sched_job_unschedulable`. Recorded fields include scheduler/ring name, device name, queue depth, in-flight credit count, fence context/seqno, and `drm_client_id`.

Dependencies/integration: used by `sched_entity.c` and `sched_main.c`; relies on `drm_sched_job_arm()` having run so `sched_job->sched` and `sched_job->s_fence` are valid, which the file documents explicitly. `TRACE_INCLUDE_PATH` is set to the scheduler directory for `define_trace.h`.

Risks: the trace ABI is documented as stable for several events, so field/layout changes are compatibility-sensitive. The tracepoints also assume scheduler/fence members are initialized correctly.

Study notes: this file documents the scheduler lifecycle well. The comments around stable trace events are effectively part of the subsystem contract.
