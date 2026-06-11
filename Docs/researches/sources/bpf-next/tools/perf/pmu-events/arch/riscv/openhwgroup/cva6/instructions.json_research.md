# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/instructions.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/instructions.json`
Purpose: CVA6 retired-instruction event table with a small, ISA-oriented set. Important symbols include load/store retirement, exception paths, branch/call/return retirement, and coarse integer vs floating-point retirement classes. Integration is a compact PMU surface for perf on CVA6 rather than a full pipeline taxonomy. Risks/study notes: there is no cycle counter in this file, so analysis usually needs sibling files or standard counters; descriptions suggest “encountered retired” wording in places, which is less precise than the names.
