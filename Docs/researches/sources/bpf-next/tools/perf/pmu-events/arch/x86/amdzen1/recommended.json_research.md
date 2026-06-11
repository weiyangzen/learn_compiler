# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/recommended.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/recommended.json`
Defines curated Zen 1 events and derived metrics for common perf workflows. Important symbols are metric formulas like `branch_misprediction_ratio`, `all_l2_cache_accesses`, `all_l2_cache_misses`, `all_l2_cache_hits`, `l3_read_miss_latency`, `ic_fetch_miss_ratio`, `l1_itlb_misses`, `all_remote_links_outbound`, and `nps1_die_to_dram`, plus some direct raw-event shortcuts. It integrates sibling raw-event files into a higher-level interface intended for end users. Risks: formulas depend on exact raw event names across several files and units (`L3PMC`, `DFPMC`), and `MetricConstraint: "NO_GROUP_EVENTS"` shows some aggregates cannot be scheduled together normally. Study notes: this file is the best map of which raw Zen 1 events the repository considers stable and practically useful.
