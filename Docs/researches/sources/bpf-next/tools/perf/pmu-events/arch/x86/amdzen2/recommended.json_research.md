# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/recommended.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/recommended.json`
Curated Zen 2 preset metrics/events, structurally parallel to Zen 1. Important symbols are the same major metric families: branch misprediction ratio, L2/L3 access-hit-miss aggregates, `l3_read_miss_latency`, ITLB/DTLB metrics, uop dispatch/retire counters, and data-fabric bandwidth approximations. It integrates raw events across `core`, `cache`, `memory`, and `data-fabric` into a user-facing menu. Risks: formulas depend on Zen 2-specific raw names like `bp_l1_tlb_miss_l2_tlb_miss`, so direct copy from Zen 1 formulas would break if names diverge. Study notes: the near-isomorphism with Zen 1 recommended metrics makes it a useful portability reference.
