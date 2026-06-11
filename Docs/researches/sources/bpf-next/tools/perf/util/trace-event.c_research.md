# Research: sources/bpf-next/tools/perf/util/trace-event.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/trace-event.c`
Owns the global libtraceevent handle used for tracepoint format lookup and function-resolution registration. Important functions are `trace_event__init`, lazy global init in `trace_event__init2`, `trace_event__register_resolver`, and `trace_event__tp_format(_id)`. Dependencies are tracingfs format files, plugin loading, and machine-specific resolver callbacks; integration role is tracepoint format caching for the rest of perf util. Study note: the comment explicitly calls out missing global cleanup, so this is intentionally process-lifetime state.
