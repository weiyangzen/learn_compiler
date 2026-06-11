# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/microarch.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet/microarch.json`
Purpose: generic Bullet microarchitectural stall/interlock/mispredict table. Important symbols cover address generation, long latency, CSR, I/D-cache blocking, branch direction/target misprediction, pipeline flush, replay, integer mul/div interlock, and FP interlock. Integration complements the generic instruction/memory files. Risks/study notes: compared with subvariants, this generic file lacks trace or TLB stall extras.
