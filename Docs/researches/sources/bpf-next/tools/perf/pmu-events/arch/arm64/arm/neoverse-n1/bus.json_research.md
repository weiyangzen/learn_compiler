# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/bus.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/bus.json`
Purpose: Neoverse-N1 bus event file with strong local documentation. It defines `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, and `BUS_ACCESS_WR`, explicitly describing beat-counted external-bus transactions and duplicate-cycle behavior. Integration is as a documented bus-traffic source for perf; study note is that the lack of `CPU_CYCLES` here is intentional because that lives in `general.json`.
