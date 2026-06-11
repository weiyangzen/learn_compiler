# Research: sources/bpf-next/tools/lib/perf/include/internal/cpumap.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/internal/cpumap.h`
- Purpose: internal definition of refcounted/sized `perf_cpu_map`.
- Important symbols: `DECLARE_RC_STRUCT(perf_cpu_map)`, trailing-flex-array layout, `perf_cpu_map__alloc()`, `perf_cpu_map__idx()`, `perf_cpu_map__is_subset()`, `perf_cpu_map__refcnt()`.
- Integration role: internal storage contract behind public opaque cpumap API, plus RC-check compatibility.
- Study notes: structure is sorted-array based and meant for index-stable CPU addressing rather than sparse CPU-number indexing.
