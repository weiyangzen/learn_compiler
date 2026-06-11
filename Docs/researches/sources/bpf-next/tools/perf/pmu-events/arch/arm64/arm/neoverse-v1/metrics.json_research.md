# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/metrics.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/metrics.json`
Purpose: V1 metric catalog. It mixes classic miss-ratio/MPKI/operation-mix metrics with topdown pseudo-metrics `backend_bound`, `frontend_bound`, `bad_speculation`, and `retiring`, and visibly assumes an 8-slot machine in some formulas. Integration is perf metric evaluation for V1; risks are denominator-zero conditions and hardcoded slot-width assumptions.
