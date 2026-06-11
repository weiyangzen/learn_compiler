# Research: sources/bpf-next/tools/tracing/rtla/src/trace.h

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/trace.h`
- Purpose: exposes trace-instance and event-list APIs to rtla components.
- Important symbols/config: `struct trace_events` stores linked-list event specs plus optional filter/trigger text and enable flags; `struct trace_instance` owns tracefs instance, local TEP handle, `trace_seq`, and counters for `missed_events`/`processed_events`.
- Dependencies/integration: consumers include timerlat and likely other rtla tools; functions cover tracer enable/disable, instance lifecycle, trace persistence, event enable/disable, and buffer sizing.
- Risks/study notes: `get_trace_seq()` is declared here but not defined in the visible subset, so its implementation must exist elsewhere; callers depend on correct pairing of `trace_events_enable()` and `trace_events_destroy()` to avoid stale filters/triggers.
