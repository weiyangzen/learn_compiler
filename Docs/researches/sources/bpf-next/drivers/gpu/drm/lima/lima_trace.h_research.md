# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_trace.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_trace.h`
Purpose: declares two trace events, `lima_task_submit` and `lima_task_run`, via a shared `DECLARE_EVENT_CLASS(lima_task)`. Key fields captured are fence `context`, `seqno`, and scheduler pipe name from `task->base.sched->name`, making this file the tracing schema for scheduler activity. Risk: both trace fields are declared as `unsigned int`, while fence context/seqno are wider in DRM fence infrastructure, so long-running systems could see truncation in trace output.
