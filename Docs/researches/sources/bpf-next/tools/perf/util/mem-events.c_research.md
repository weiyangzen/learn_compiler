# Research: sources/bpf-next/tools/perf/util/mem-events.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/mem-events.c`
- Purpose: perf memory-event configuration, support probing, CLI event-string generation, and decoding/formatting of sampled memory data-source fields.
- Important symbols/config:
  - Global defaults: `perf_mem_events__loads_ldlat = 30`, `perf_mem_events[]`, and `perf_mem_record[]`.
  - PMU discovery/config: `perf_mem_events_find_pmu()`, `perf_pmu__mem_events_num_mem_pmus()`, `perf_pmu__mem_events_parse()`, `perf_pmu__mem_events_init()`, `perf_mem_events__record_args()`.
  - Formatting helpers: `perf_mem__op/lvl/snp/tlb/lck/blk_scnprintf()` and `perf_script__meminfo_scnprintf()`.
  - Statistics decoding: `c2c_decode_stats()` and `c2c_add_stats()`.
  - Histogram bucketing: `mem_stat_index()` and `mem_stat_name()`.
- Dependencies: PMU/PMU-scan APIs, sysfs layout, CPU maps, `mem_info`, `union perf_mem_data_src`, symbolized memory info.
- Integration role: turns PMU-specific memory events into recordable `-e` arguments and later turns `data_src` bitfields into readable output and cache-to-cache stats.
- Risks:
  - Support detection is filesystem-driven and PMU-layout-dependent.
  - Global `perf_mem_record[]` state is process-wide, not per-session.
  - `perf_pmu__mem_events_init()` returns `-ENOENT` if any scanned mem PMU init fails, which may be stricter than expected.
- Study notes: split this file into two halves mentally: event selection/probing at the top, and decode/pretty-print/statistics at the bottom.
