# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/bus.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/bus.json`
Architectural bus/clock event list for AmpereOne, including `CPU_CYCLES`, `BUS_CYCLES`, read/write/sharedness classes, `BUS_ACCESS`, and `CNT_CYCLES`. It feeds generic utilization formulas in metrics; risk is semantic overlap between `CPU_CYCLES` and `CNT_CYCLES`, which requires knowing perf’s exact PMU alias handling.
