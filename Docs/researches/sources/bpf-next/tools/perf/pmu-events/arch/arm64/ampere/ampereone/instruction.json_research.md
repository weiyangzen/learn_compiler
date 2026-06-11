# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/instruction.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/instruction.json`
Instruction/operation event table mixing architectural instruction classes with one custom `NOP_SPEC` event (`0x100`). It is a core dependency for operation-mix and IPC-style metrics; study note: `INST_SPEC`, `OP_SPEC`, and `OP_RETIRED` have different semantic levels, so formulas need care when mixing instruction and micro-op domains.
