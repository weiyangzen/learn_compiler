# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/metrics.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/metrics.json`
Purpose: N3 metric catalog with detailed topdown decomposition. Important symbols include many frontend/backend sub-bound metrics, branch subtype ratios, FP precision/intensity metrics, SVE predicate effectiveness, and pseudo-metrics `backend_bound`, `frontend_bound`, `bad_speculation`, and `retiring`; formulas visibly assume a 5-slot machine in several expressions. Integration is advanced perf metric evaluation; major risks are denominator-zero handling, strong dependence on many subtype events, and hardcoded slot-width/model assumptions.
