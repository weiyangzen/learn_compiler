# Research: sources/bpf-next/samples/trace_events/trace_custom_sched.h

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/trace_events/trace_custom_sched.h`
- Purpose / key symbols: defines two `TRACE_CUSTOM_EVENT`s, `sched_switch` and `sched_waking`, each with custom payload fields and printing logic, then includes `define_custom_trace.h`.
- Dependencies / integration / risks / study notes: depends on having already included the underlying event header (`trace/events/sched.h`) in the C file and on the local include path setup; integration role is schema-only, with runtime attachment performed elsewhere; study note is that custom events must mirror the original `TP_PROTO`/`TP_ARGS` exactly.
