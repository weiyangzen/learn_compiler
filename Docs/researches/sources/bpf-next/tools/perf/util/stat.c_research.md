# Research: sources/bpf-next/tools/perf/util/stat.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/stat.c`
- Purpose: core statistics accumulation and aggregation layer for `perf stat`, including per-run stats, per-aggregation counts, counter merging, per-package filtering, and stat-event record ingestion.
- Important symbols/config: Welford-style helpers `update_stats()`, `avg_stats()`, `stddev_stats()`; allocation/reset/free paths for `perf_stat_evsel` and `perf_stat_aggr`; `perf_stat_process_counter()` aggregates scaled counts; `perf_stat_merge_counters()` merges aliases; `perf_event__process_stat_event()` loads stat records into `evsel->counts`.
- Dependencies/integration: relies on `evsel/evlist`, count storage, CPU/thread maps, aggregation IDs, hybrid/uncore alias handling, and session event decoding. `stat-display.c` consumes the populated `stats/aggr` structures later.
- Risks/study notes: per-package dedup uses a hashmap keyed by `(die,socket)` and ignores non-running samples, which is correct but easy to break. Aggregation failure propagation intentionally zeroes a whole bucket for consistent interval output. `stddev_stats()` returns standard error of the mean, not raw sample standard deviation.
