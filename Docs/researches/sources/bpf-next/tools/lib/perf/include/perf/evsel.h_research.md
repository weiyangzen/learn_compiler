# Research: sources/bpf-next/tools/lib/perf/include/perf/evsel.h

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/evsel.h`
Public API for a single perf event selector plus readback shape `struct perf_counts_values`, which normalizes `val/ena/run/id/lost` results across read formats. Important symbols are open/close, mmap access, per-CPU/thread enable/disable, accessors for maps/attrs, and `perf_counts_values__scale()`; integration risk is that callers must align expectations with kernel `read_format` and with whether mmap-based fast reads are available.
