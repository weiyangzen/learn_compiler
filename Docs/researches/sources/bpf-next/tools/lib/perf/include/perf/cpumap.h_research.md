# Research: sources/bpf-next/tools/lib/perf/include/perf/cpumap.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/cpumap.h`
- Purpose: public libperf CPU map API and iteration macros.
- Important symbols: `struct perf_cpu`, opaque `struct perf_cpu_map`, constructors, set operations, queries, and `perf_cpu_map__for_each_*` macros.
- Integration role: public topology abstraction consumed by libperf clients and by internal event-list propagation logic.
- Risks/study notes: API intentionally treats empty maps and “any CPU” specially; `perf_cpu_map__nr()` semantics are unusual and must be read with `perf_cpu_map__cpu()` comments to avoid off-by-one or dummy-entry mistakes.
