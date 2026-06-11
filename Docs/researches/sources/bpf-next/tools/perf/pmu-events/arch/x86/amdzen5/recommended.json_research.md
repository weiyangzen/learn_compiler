# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/recommended.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/recommended.json`
Purpose: curated Zen 5 metrics spanning branch prediction, cache/TLB behavior, FP stalls, memory controller health, and data-fabric bandwidth.

Important symbols/configuration: metric names are user-facing and grouped with `MetricGroup`. Expressions mix raw events, derived metrics (`instructions`, `duration_time`), and cross-file events. The data-fabric section explicitly sums per-channel/link counters and applies pre-chosen `ScaleUnit` values such as `6.4e-5MB/s` or `3.2e-5MB/s` based on beat width.

Dependencies/integration: this file is the integration hub. It pulls from decode, execution, inst-cache, load-store, l2-cache, l3-cache, memory-controller, data-fabric, and external branch-prediction definitions (`bp_l1_tlb_miss_*`). It also uses the standard `instructions` alias.

Risks: the file encodes hardware knowledge in formulas, especially byte-per-beat scaling and which channels belong to each family. Any missing per-channel term silently underreports bandwidth. Several metrics depend on event names not present in this subset, so local validation requires the rest of the architecture tree.

Study notes: use this as the quickest map of which raw events matter operationally. It also reveals the intended stable public metric surface for Zen 5.
