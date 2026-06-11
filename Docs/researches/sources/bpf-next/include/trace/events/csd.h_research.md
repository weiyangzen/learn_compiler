# Research: sources/bpf-next/include/trace/events/csd.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/csd.h`
- Purpose: tracepoints around `smp_call_function*` queueing and execution.
- Important symbols/configuration: `csd_queue_cpu` records target CPU, callsite, callback, and `call_single_data_t`; `csd_function_entry/exit` share the `csd_function` event class for the callback execution phase.
- Dependencies: `linux/tracepoint.h`.
- Integration role: provides visibility into cross-CPU function dispatch and completion correlation via the `csd` pointer.
- Risks: largely pointer/symbol based; practical usefulness depends on symbol resolution and matching queue/entry/exit by `csd`.
- Study notes: the split between queue-time and execution-time events is the main structure to follow.
