# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gpu_scheduler.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gpu_scheduler.c`
Purpose: thin Xe wrapper around DRM GPU scheduler adding an in-band scheduler message queue processed on submit workqueues. Important symbols: `xe_sched_init()/fini()`, `xe_sched_submission_start/stop/resume_tdr()`, `xe_sched_add_msg(_locked/_head)`, private message dequeue/work helpers. Dependencies/integration: composes `drm_sched_*` with Xe backend ops (`process_msg`) and a spinlock-protected linked list of `xe_sched_msg`. Risks/study notes: message processing is suppressed when the underlying DRM scheduler is stopped; only one message is processed per work invocation, with requeueing if more remain, which keeps ordering but can affect latency under bursts.
