# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/sve.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/sve.json`
Purpose: V1 SVE event file. It tracks total SVE ops, predicate shapes, and first-fault loads, but is narrower than N2/N3 because it lacks `SVE_PRED_NOT_FULL_SPEC` and integer-width SIMD/SVE class counters in the visible prompt. Integration is for SVE mix/effectiveness metrics where available; study note is that V1’s visible SVE surface is smaller than later Neoverse cores.
