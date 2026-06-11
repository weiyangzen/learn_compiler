# Research: sources/bpf-next/tools/lib/perf/include/internal/threadmap.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/internal/threadmap.h`
- Purpose: internal thread-map storage declarations.
- Important symbols: `struct thread_map_data`, `struct perf_thread_map`, `perf_thread_map__realloc()`.
- Dependencies: refcounting and pid/comm storage.
- Integration role: companion to cpumap for thread-scoped perf event opening; consumed by `evsel`/`evlist`.
- Study notes: only partial API is visible here; map stores `err_thread`, suggesting constructors can preserve parsing/allocation failure position.
