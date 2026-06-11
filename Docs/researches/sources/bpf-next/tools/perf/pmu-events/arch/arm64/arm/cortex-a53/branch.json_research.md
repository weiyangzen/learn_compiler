# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/branch.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a53/branch.json`
Cortex-A53 branch file is mostly custom rather than architectural: `BR_COND`, several indirect-branch mispredict flavors, plus `BR_INDIRECT_SPEC`. It suggests older PMU support where explicit encodings are preferred over broad `ArchStdEvent` coverage.
