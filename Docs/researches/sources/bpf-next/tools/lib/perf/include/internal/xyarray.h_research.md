# Research: sources/bpf-next/tools/lib/perf/include/internal/xyarray.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/internal/xyarray.h`
- Purpose: generic 2D rectangular storage helper used for fd/mmap/sample-id matrices.
- Important symbols: `struct xyarray`, `xyarray__new/delete/reset`, `xyarray__entry()`, `xyarray__max_x/max_y()`.
- Dependencies: aligned flexible array storage and simple bounds checks.
- Integration role: underpins `perf_evsel` tables indexed by cpu-map index and thread index rather than sparse IDs.
- Study notes: `xyarray__entry()` returns `NULL` on bounds overflow, which many callers treat as hard error paths.
