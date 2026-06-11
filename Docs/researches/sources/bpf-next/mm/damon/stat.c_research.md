# Research: sources/bpf-next/mm/damon/stat.c

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/damon/stat.c`
- Purpose: lightweight DAMON consumer that turns monitoring results into coarse exported metrics such as estimated bandwidth and idle-time percentiles.
- Important symbols/config: module params `enabled`, `estimated_memory_bandwidth`, `memory_idle_ms_percentiles[101]`, and `aggr_interval_us`; `damon_stat_build_ctx()` hardcodes a paddr monitor with interval auto-tuning goal.
- Dependencies: DAMON core, system RAM walking, kernel sort helpers, and jiffies/timer helpers.
- Integration role: self-contained observer module; it starts a DAMON worker and periodically copies derived stats into module parameters for readers.
- Risks: region sorting assumes a single target and allocates one pointer array sized from that target; percentile computation depends on nonzero `total_sz`; stats refresh is throttled to every 5 seconds regardless of DAMON aggregation cadence.
- Study notes: `damon_stat_idletime()` encodes “hotter than idle” regions as negative values so the sorter places accessed regions before increasingly idle ones.
