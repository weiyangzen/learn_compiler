# Research: sources/bpf-next/tools/lib/perf/internal.h

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/internal.h`
Internal logging shim declaring `libperf_print()` and severity macros (`pr_err` through `pr_debug3`) that prepend `"libperf: "`. It depends on `perf/core.h` for log-level enums and is the common diagnostics surface for C sources; risk is minimal, but it is part of the library’s internal observability contract.
