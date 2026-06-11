# Research: sources/bpf-next/tools/perf/util/probe-event.h

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/probe-event.h`
Public structures and APIs for probe-event parsing/conversion. It defines the user-facing and kernel-facing representations (`perf_probe_*` vs `probe_trace_*`), probe configuration globals, line-range support, copy/cleanup helpers, conversion/apply/show entry points, and a few arch hooks. Integration role: this header is the central contract for perf-probe code paths and for architecture-specific post-processing. Study note: the dual representation is the key idea here: `perf_probe_event` captures CLI intent, while `probe_trace_event` matches what the kernel tracing interfaces accept.
