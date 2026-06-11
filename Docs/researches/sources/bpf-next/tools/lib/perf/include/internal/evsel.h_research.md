# Research: sources/bpf-next/tools/lib/perf/include/internal/evsel.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/internal/evsel.h`
- Purpose: internal `perf_evsel` and sample-ID metadata definitions.
- Important symbols: `struct perf_sample_id_period`, `struct perf_sample_id`, `struct perf_evsel`, allocation/free helpers, `perf_evsel__attr_has_per_thread_sample_period()`.
- Dependencies: perf UAPI attr types, internal cpumap, linked lists, hash lists.
- Integration role: internal backing for public event selector API, including sample ID -> evsel/cpu/tid resolution and per-thread period accumulation.
- Risks/study notes: union inside `perf_sample_id` switches between single `period` and hash buckets of per-thread periods; misuse depends on event attr invariants documented in comments.
