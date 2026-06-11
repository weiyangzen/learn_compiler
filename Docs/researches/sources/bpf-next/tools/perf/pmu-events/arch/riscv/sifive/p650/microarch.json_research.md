# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/microarch.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/microarch.json`
Purpose: P650 microarchitectural stall/interlock/mispredict table. Important symbols match Bullet-07 plus `TRACE_STALL`, giving some visibility into trace backpressure. Integration complements P650 memory data, especially for replay and blocking analysis. Risks/study notes: translation-heavy issues still require correlating this file with the richer memory.json rather than relying on explicit TLB stall counters.
