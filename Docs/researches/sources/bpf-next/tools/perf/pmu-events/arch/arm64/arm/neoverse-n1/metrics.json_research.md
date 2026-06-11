# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/metrics.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/metrics.json`
Purpose: N1 derived metric definitions. Important symbols include IPC, branch/DTLB/ITLB/cache miss ratios and MPKIs, operation-mix percentages, and stalled-cycle percentages, all expressed from the event names defined in sibling JSON files. Integration is direct into perf metric evaluation; risks are division-by-zero if denominators vanish and the assumption that referenced events are available and comparable on the target PMU.
