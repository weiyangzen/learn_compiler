# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/instruction.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/instruction.json`
Purpose: P550 retired-instruction taxonomy, structurally identical to generic Bullet. Important symbols are the same retirement buckets across exceptions, loads/stores, atomics, control transfers, arithmetic, and FP categories. Integration is stable perf naming on P550 systems. Risks/study notes: sameness with Bullet suggests common PMU programming model, but that is only an observation from these visible tables.
