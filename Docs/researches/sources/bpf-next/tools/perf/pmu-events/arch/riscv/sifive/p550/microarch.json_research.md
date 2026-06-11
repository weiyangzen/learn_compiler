# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/microarch.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/microarch.json`
Purpose: P550 microarchitectural stall/interlock/mispredict table. Important symbols match the generic Bullet microarch set without the trace or explicit TLB-stall additions seen elsewhere. Integration is as the root-cause companion to P550 instruction and memory profiling. Risks/study notes: because memory.json adds MMU detail but microarch.json does not, translation bottlenecks may need cross-file interpretation.
