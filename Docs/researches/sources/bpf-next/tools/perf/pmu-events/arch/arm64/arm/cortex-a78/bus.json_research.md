# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/bus.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/bus.json`
Purpose: A78 bus/cycle file. It extends the usual bus set with `CNT_CYCLES`, separating constant-frequency timer-style cycles from `CPU_CYCLES`. Integration role is important for metric authors choosing frequency-stable vs core-clock denominators; risk is no local explanation of when to prefer each denominator.
