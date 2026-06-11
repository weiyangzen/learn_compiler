# Research: sources/bpf-next/tools/lib/perf/include/perf/mmap.h

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/mmap.h`
Small public API for consuming perf ring buffers: initialize a read pass, fetch `union perf_event` records, acknowledge consumption, and finish the pass. It depends on opaque `perf_mmap` and the record definitions in `perf/event.h`; this is the user-facing entry point into the more complex ring-buffer logic implemented in `mmap.c`.
