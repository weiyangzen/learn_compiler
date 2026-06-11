# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/general.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/general.json`
Purpose: N2-v2 general clock-source definitions. It exposes both `CPU_CYCLES` and constant-frequency `CNT_CYCLES`. Integration is important for choosing stable-clock vs core-clock denominators in metrics; study note is that only `CPU_CYCLES` appears in the visible metric formulas here.
