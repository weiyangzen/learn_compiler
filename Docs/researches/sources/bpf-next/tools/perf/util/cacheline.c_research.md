# Research: sources/bpf-next/tools/perf/util/cacheline.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/cacheline.c`
- Purpose: runtime discovery of cache-line size.
- Important symbols/config: `cacheline_size()` with static cached result; fallback `cache_line_size()` implementation via sysfs when `_SC_LEVEL1_DCACHE_LINESIZE` is unavailable.
- Dependencies/integration: uses `sysconf` or `sysfs__read_int`, and `pr_debug` in fallback mode.
- Risks: zero/unknown size can persist if discovery fails; no synchronization around first initialization, though benign here.
- Study notes: the sysfs fallback hardcodes CPU0 index0 coherency line size.
