# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/general.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/general.json`
Defines T410 baseline cycle counters plus raw `CPU_SLOT`, whose description explains different increments in ST vs SMT partitioned mode. This file is crucial because many T410 metrics normalize by `CPU_SLOT` rather than `CPU_CYCLES`. Risk is that slot-based formulas implicitly depend on the SMT mode model described here.
