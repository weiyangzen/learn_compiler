# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/bus.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/bus.json`
Purpose: A77 bus/core cycle and transfer aliases. It defines `CPU_CYCLES`, `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, and `BUS_ACCESS_WR` with no local commentary. Integration is simple perf event exposure; study risk is that duplicate/beat semantics are implicit rather than explained here.
