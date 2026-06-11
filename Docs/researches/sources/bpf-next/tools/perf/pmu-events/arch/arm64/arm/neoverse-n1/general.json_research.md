# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/general.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/general.json`
Purpose: N1 general core-cycle file. It only publishes `CPU_CYCLES`, explicitly defined as the physical CPU logic clock. Integration role is as the denominator for many metrics; risk is none beyond distinguishing it from timer-style counters on later CPUs.
