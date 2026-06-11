# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/instruction.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a73/instruction.json`
A73 instruction file provides common retire/speculate classes, but is missing some exclusives present on neighboring cores (`STREX_PASS_SPEC` absent). It is enough for basic operation mix and barrier profiling.
