# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/microarch.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/microarch.json`
Purpose: legacy C900 pipeline, LSU, branch-prediction, interrupt, and stall counters. Important symbols include LSU speculation failures and queue discards, branch prediction success/failure totals, interrupt acknowledge/off cycles, and stage-specific stall cycles (`IFU_STALLED_CYCLE`, `IDU_STALLED_CYCLE`, `SYNC_STALL`). Integration role is root-cause analysis alongside the cache/instruction tables. Risks/study notes: descriptions carry extra architectural detail in `PublicDescription`; some counters are event counts while others are cycles, so interpretation must respect units.
