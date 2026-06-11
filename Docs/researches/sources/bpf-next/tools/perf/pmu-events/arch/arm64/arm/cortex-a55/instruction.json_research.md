# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a55/instruction.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a55/instruction.json`
A55 instruction file includes both retire and speculative class counters, sufficient for IPC, branch-retire, and operation-mix analysis. It lacks `OP_SPEC`/`OP_RETIRED`, so it is less suited to micro-op topdown work than A510/A710.
