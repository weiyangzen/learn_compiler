# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/firmware.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/firmware.json`
Purpose: generic Bullet directory alias list for shared SBI firmware events. Only `ArchStdEvent` names are present, so this file depends on the shared RISC-V firmware catalog. Integration role is the same vendor-surface glue seen in the subvariant directories. Risks/study notes: since this generic directory lacks some sibling files present in `bullet-07`/`bullet-0d`, consumers should not assume identical coverage.
