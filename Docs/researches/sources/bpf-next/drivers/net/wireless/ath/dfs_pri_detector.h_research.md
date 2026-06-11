# Research: sources/bpf-next/drivers/net/wireless/ath/dfs_pri_detector.h

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/dfs_pri_detector.h`
- Purpose: Internal/public declarations for PRI detector state objects.
- Important symbols: `struct pri_sequence`, `struct pri_detector`, `pri_detector_init()`, external `global_dfs_pool_stats`.
- Dependencies/config: Linux lists; relies on radar-spec and pulse types from `dfs_pattern_detector.h`.
- Integration role: Bridges detector implementation and higher-level DFS code.
- Risks: Exposes internal fields (`sequences`, `pulses`, counters), so consumers must avoid direct mutation outside the intended methods.
- Study notes: `window_size` and `max_count` are per-detector derived limits, not global constants.
