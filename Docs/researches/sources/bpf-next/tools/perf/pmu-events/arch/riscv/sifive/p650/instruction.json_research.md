# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/instruction.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/instruction.json`
Purpose: P650 retired-instruction event table. Important symbols again cover exceptions, integer/FP load/store, atomics, system instructions, control flow, arithmetic, and FP subtypes. Integration is consistent perf naming across SiFive families. Risks/study notes: identical naming across families helps tooling reuse but also means users must rely on directory path for core specificity.
