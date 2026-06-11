# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_sched.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_sched.c`
Purpose: implements Lima’s DRM GPU scheduler backend, task lifetime, custom fence allocation, runtime-PM wrapping, timeout handling, recovery, and optional error-state dumping. Important symbols: `lima_fence`, `lima_sched_run_job`, `lima_sched_timedout_job`, `lima_sched_build_error_task_list`, and `lima_sched_pipe_task_done`; the file ties together `drm_sched`, `dma_fence`, MMU switching, L2 flushes, runtime PM, BO references, and tracepoints. Risks/study notes: `lima_sched_task_init()` increments GEM refs before `drm_sched_job_init()` and does not release them on that failure path, so it is worth auditing for a leak; the error-dump path is memory-heavy and copies full BO contents, so study the add/run/timeout/free flow as the core execution pipeline.
