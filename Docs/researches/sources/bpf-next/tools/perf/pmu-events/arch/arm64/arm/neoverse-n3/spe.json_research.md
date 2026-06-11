# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/spe.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/spe.json`
Purpose: N3 SPE file with extended sample categorization. Beyond the base sample counters, it adds sample-feed subtypes for branches, loads, stores, generic operation filters, event filters, and latency-threshold filters. Integration supports debugging SPE filter behavior; risk is that these are sampler-pipeline counters, not workload-intrinsic rates.
