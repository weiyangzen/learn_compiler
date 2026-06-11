# Research: sources/bpf-next/include/trace/events/workqueue.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/workqueue.h`
- Purpose: lifecycle tracing for workqueue queueing, activation, and execution.
- Important symbols/config: `workqueue_queue_work` records both requested CPU and actual pool CPU plus workqueue name; execute start/end expose `%ps` function symbols.
- Dependencies/integration: depends on `struct pool_workqueue` and `struct work_struct`; core to tracing deferred-work flow and CPU placement.
- Risks/study notes: only function pointers and queue metadata are captured, not duration directly; duration must be inferred from start/end pairs.
