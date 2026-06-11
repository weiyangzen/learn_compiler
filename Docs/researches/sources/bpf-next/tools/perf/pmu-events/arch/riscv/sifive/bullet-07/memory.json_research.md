# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/memory.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-07/memory.json`
Purpose: Bullet-07 cache and TLB miss table. Key symbols include `ICACHE_MISS`, `DCACHE_MISS`, `DCACHE_RELEASE`, and ITLB/DTLB/UTLB misses, which together describe front-end, data, and translation behavior. Integration is standard perf exposure for memory hierarchy analysis. Risks/study notes: only misses and writeback are exposed here, not accesses, so miss-rate calculations need other counters.
