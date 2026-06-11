# Research: sources/bpf-next/tools/perf/util/counts.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/counts.c`
- Purpose: allocation and reset helpers for per-CPU/per-thread counter storage associated with an `evsel`.
- Important symbols/config: `perf_counts__new/delete/reset`; `evsel__alloc_counts`, `evsel__free_counts`, `evsel__reset_counts`.
- Dependencies: `xyarray`, `perf_cpu_map`, `perf_thread_map`, `evsel`, and `zalloc`.
- Integration role: creates the backing storage for sampled/counting values and a parallel boolean “loaded” matrix.
- Risks: memory shape depends directly on cpu/thread map sizes; callers must keep those maps stable for the lifetime of allocated counts.
- Study notes: `perf_counts` bundles two arrays: actual `perf_counts_values` and per-cell load-state flags.
