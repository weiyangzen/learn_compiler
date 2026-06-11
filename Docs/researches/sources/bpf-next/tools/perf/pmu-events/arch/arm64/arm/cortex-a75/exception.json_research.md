# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/exception.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/exception.json`
A75 exception file includes `EXC_TAKEN`, `EXC_UNDEF`, `EXC_HVC`, plus a detailed `EXC_TRAP_HYP` custom event. The description explicitly notes EL-access restrictions, which matters for visibility.
