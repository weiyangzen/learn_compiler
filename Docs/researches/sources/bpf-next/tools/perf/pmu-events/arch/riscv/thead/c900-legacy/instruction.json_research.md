# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/instruction.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/instruction.json`
Purpose: legacy C900 instruction and branch event table. Important symbols include branch/jump retirement and misprediction, store and load/store retirement, vector/CSR/sync/FP classes, unaligned access retirement, and system control-flow events like `INST_ECALL` and `INST_LONG_JP`. Integration is a mixed retired-instruction and control-behavior PMU surface. Risks/study notes: event coverage is uneven by design, emphasizing branches and architectural classes rather than a complete ISA mix.
