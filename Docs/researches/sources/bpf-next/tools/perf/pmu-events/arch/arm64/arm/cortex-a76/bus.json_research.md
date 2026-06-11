# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/bus.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/bus.json`
Purpose: A76 core/bus activity aliases. Important entries are `CPU_CYCLES`, `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, and `BUS_ACCESS_WR`, with `BUS_CYCLES` explicitly documented as duplicating `CPU_CYCLES`. Integration role is standard counter exposure for perf bandwidth/traffic views; study note is that beat-count semantics for `BUS_ACCESS*` matter, and two entries have no local descriptions.
