# Research: sources/bpf-next/tools/perf/util/values.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/values.c`
Aggregates read values by `(pid, tid, evsel)` and prints them either as a pretty per-thread table or raw tuples. Important functions are `perf_read_values_init/destroy`, thread/counter growth helpers, `perf_read_values_add_value`, and the two display paths. Dependencies are `evsel__name`, debug logging, and dynamic arrays. Risks are in manual realloc growth and formatting scalability; the data model is intentionally simple and potentially O(threads * counters) for updates/printing.
