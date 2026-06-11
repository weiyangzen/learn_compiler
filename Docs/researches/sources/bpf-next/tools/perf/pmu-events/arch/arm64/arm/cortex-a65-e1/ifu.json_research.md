# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/ifu.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a65-e1/ifu.json`
Frontend-heavy IFU event catalog for A65-E1: I-cache/TLB miss wait, micro-predictor hits/misses/corrections, thread arbitration, idle transitions, under-miss behavior, and instruction pushes. It suggests a multithread-aware frontend pipeline; risk is that these counters are specialized and require unit-level architectural knowledge to interpret correctly.
