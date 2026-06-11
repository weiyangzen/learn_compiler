# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/branch.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a510/branch.json`
Cortex-A510 branch file mixes architectural aliases with rich custom branch predictor counters for conditional/indirect/return prediction and address-vs-condition mispredicts. It supports fine-grained branch diagnosis; note the descriptions explicitly mention MMU-off behavior, which matters for interpretation.
