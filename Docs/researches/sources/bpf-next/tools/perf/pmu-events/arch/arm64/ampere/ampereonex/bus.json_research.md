# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/bus.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/bus.json`
Reduced architectural bus/clock event set for AmpereOneX: `CPU_CYCLES`, `BUS_CYCLES`, read/write bus accesses, `BUS_ACCESS`, and `CNT_CYCLES`. Compared with AmpereOne it omits sharedness/access-type refinements, so metrics here can compute utilization but not bus traffic mix.
