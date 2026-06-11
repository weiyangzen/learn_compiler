# Research: sources/bpf-next/tools/lib/perf/xyarray.c

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/xyarray.c`
Implements a small zero-initialized 2D array helper storing geometry (`max_x`, `max_y`, `row_size`, `entry_size`, `entries`) and contiguous contents. It depends on `internal/xyarray.h` and `linux/zalloc.h`; integration role is generic storage for other libperf internals, with straightforward risks around integer multiplication sizing and callers respecting bounds.
