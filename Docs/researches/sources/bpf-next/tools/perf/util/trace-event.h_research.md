# Research: sources/bpf-next/tools/perf/util/trace-event.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/trace-event.h`
Public interface for trace-event metadata, tracepoint format loading, tracing-data serialization, scripting ops, and sample-flag formatting. Important configuration is the libtraceevent version compatibility macro and `tep_field_is_relative()` shim. Integration role is broad: tracepoint decoding, scripting, and tracing-data transport all meet here. Study note: this header exposes multiple subsystems because perf’s tracepoint path is layered atop libtraceevent rather than hiding it.
