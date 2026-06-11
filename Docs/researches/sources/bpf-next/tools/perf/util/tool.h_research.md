# Research: sources/bpf-next/tools/perf/util/tool.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/tool.h`
Defines the callback types and the `struct perf_tool` vtable-like object used across perf event processing. Important configuration bits are `ordered_events`, timestamp-ordering requirements, namespace/cgroup interest flags, split/deferred-callchain behavior, and feature-header display mode. Integration role is central API contract between session readers and consumers; study note: every callback signature maps to a specific perf record family, so this header is the event ABI surface for tools.
