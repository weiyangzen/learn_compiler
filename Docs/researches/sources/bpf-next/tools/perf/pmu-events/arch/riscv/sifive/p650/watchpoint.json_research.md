# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/watchpoint.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/watchpoint.json`
Purpose: P650 watchpoint event definitions. Key symbols are eight numbered watchpoint counters, all qualified by “action=8”. Integration role is hardware debug observability within perf rather than general performance metrics. Risks/study notes: counters are only meaningful when the external watchpoint registers are configured consistently.
