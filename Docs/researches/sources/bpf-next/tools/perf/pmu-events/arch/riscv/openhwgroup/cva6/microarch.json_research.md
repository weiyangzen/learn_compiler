# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/microarch.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/microarch.json`
Purpose: CVA6 branch, scoreboard, fetch-empty, and generic pipeline-stall events. Important symbols are `BRANCH_MISPREDICTS`, `MSB_FULL`, `INSTRUCTION_FETCH_EMPTY`, and `PIPELINE_STALL`, which together point at front-end and scheduling pressure. Integration is as the microarchitectural companion to the instruction/memory tables. Risks/study notes: categories are coarse, so they help localization but not fine attribution; `MSB_FULL` assumes readers know CVA6 scoreboard terminology.
