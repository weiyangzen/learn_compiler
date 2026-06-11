# Research: sources/bpf-next/tools/perf/util/counts.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/counts.h`
- Purpose: declarations and inline accessors for `struct perf_counts`.
- Important symbols/config: `struct perf_counts { scaled, values, loaded }`; inline accessors `perf_counts()`, `perf_counts__is_loaded`, `perf_counts__set_loaded`.
- Dependencies: `internal/xyarray.h`, `perf/evsel.h`, Linux integer types.
- Integration role: common API used by event-reading code to fill and query counter cells.
- Risks: inline accessors assume valid indices and allocated arrays.
- Study notes: `scaled` is stored per-counts object, not per cell.
