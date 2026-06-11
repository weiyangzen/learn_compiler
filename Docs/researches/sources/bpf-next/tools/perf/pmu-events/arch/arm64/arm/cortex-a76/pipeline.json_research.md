# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/pipeline.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/pipeline.json`
Purpose: top-level A76 pipeline stall aliases. `STALL_FRONTEND` and `STALL_BACKEND` are locally described in cycle terms: no fetched instructions to dispatch vs resource-constrained dispatch blockage. Integration is direct support for cycle-accounting metrics; study note is that both are cycle counters, not slot counters.
