# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/microarch.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/microarch.json`
Purpose: Bullet-07 stall/interlock and misprediction table. Important symbols cover address-generation, long-latency, CSR, integer mul/div, FP interlocks, cache blocking, replay, pipeline flush, and branch direction/target mispredictions. Integration role is root-cause analysis for throughput loss beyond raw misses and retired counts. Risks/study notes: these are cycle-like counters in many cases, so combining them naively may double-count overlapping stall conditions.
