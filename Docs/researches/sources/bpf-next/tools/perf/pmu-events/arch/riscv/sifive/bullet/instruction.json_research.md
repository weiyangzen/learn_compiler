# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/instruction.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/instruction.json`
Purpose: generic Bullet retired-instruction event table. Important symbols match the other Bullet variants: exception, integer/FP load/store, control flow, arithmetic, and FP subtype retirement events. Integration is standard perf event naming for generic Bullet cores. Risks/study notes: this file appears shared by convention across variants, so differences likely live in additional files rather than here.
