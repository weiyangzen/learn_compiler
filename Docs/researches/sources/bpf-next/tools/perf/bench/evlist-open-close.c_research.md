# Research: sources/bpf-next/tools/perf/bench/evlist-open-close.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/evlist-open-close.c`
- Purpose: microbenchmark for perf event list construction, open, mmap, enable/disable, munmap, and close cycles.
- Important symbols/configuration: `bench__create_evlist()`, `bench__do_evlist_open_close()`, static `record_opts opts`, event-string replication via `bench__repeat_event_string()`, and per-iteration timing stats.
- Dependencies/integration/risks: depends on the full parse-events and evlist configuration path, including target validation and optional UID filtering; benchmark cost includes repeated map creation and parser work, not just kernel open/close.
