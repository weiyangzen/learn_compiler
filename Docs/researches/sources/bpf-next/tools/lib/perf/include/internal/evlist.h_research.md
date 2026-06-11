# Research: sources/bpf-next/tools/lib/perf/include/internal/evlist.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/internal/evlist.h`
- Purpose: internal `perf_evlist` layout and helper declarations/macros.
- Important symbols: `struct perf_evlist`, mmap callback typedefs, iteration macros, `perf_evlist__mmap_ops()`, ID-add/reset helpers, leader setup helpers.
- Dependencies: intrusive lists, fdarray, internal cpumap/evsel definitions.
- Integration role: shared private contract for libperf implementation files manipulating event lists and mmap infrastructure.
- Study notes: `heads[]` is fixed-size hash table for sample ID lookup; API distinguishes normal and overwrite mmaps.
