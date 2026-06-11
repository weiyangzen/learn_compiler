# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/cache.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/cache.json`
Defines a broad Zen 1 cache/frontend/L3 event catalog: IC fetch windows, L2 request/status breakdowns, L2 prefetch outcomes, L3 slice counters, and ITLB miss/restart events. Important symbols include `ic_*`, `bp_l1_tlb_miss_l2_*`, `l2_request_g{1,2}.*`, `l2_cache_req_stat.*`, `l2_latency.*`, `l2_pf_*`, `l3_*`, and `xi_*` latency/miss counters with `Unit: "L3PMC"` where applicable. It integrates with `recommended.json`, whose derived metrics directly reference many of these event names. Risks: several events are composition helpers (`group1`, `group2`) or vague aggregations, and L3 events live on a different PMU unit than core counters. Study notes: this file supplies both numerator and denominator pieces for most Zen cache metrics.
