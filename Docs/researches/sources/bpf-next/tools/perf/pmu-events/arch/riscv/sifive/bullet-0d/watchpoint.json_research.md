# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/watchpoint.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/watchpoint.json`
Purpose: Bullet-0d watchpoint event exposure, identical in structure to Bullet-07. Key symbols are `WATCHPOINT_0` through `WATCHPOINT_7`, each tied to “action=8”. Integration is specialized debug support inside perf’s PMU event naming. Risks/study notes: semantic meaning is entirely dependent on out-of-band watchpoint setup.
