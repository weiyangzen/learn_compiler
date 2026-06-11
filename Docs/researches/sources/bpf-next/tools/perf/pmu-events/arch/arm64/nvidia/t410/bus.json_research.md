# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/bus.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/bus.json`
Defines T410 bus and CHI-facing activity with architected `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, `BUS_ACCESS_WR`, plus raw `BUS_REQUEST_*` and `L2_CHI_CBUSY0`-`CBUSY3` response-congestion counters. It supports bandwidth and interconnect-pressure analysis at the core boundary. Study note: `BUS_ACCESS` is beat-counted, so translating to bytes requires bus-width knowledge.
