# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/instruction.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/emag/instruction.json`
Instruction file mixes standard spec/retired categories with some higher-quality descriptions on `BR_RETIRED` and `BR_MIS_PRED_RETIRED`, plus a custom `NOP_SPEC`. It supports conventional IPC/operation-mix analysis, though Emag lacks the richer `OP_SPEC`/`OP_RETIRED` topdown-oriented counters seen on later Ampere cores.
