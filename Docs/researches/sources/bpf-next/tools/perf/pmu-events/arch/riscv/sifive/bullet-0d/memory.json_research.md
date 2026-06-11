# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/memory.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/bullet-0d/memory.json`
Purpose: Bullet-0d cache/TLB miss and release counters. Key symbols mirror Bullet-07: I-cache miss, D-cache miss/release, and ITLB/DTLB/UTLB misses. Integration is standard memory-side profiling. Risks/study notes: no access counters are present, so ratios still need baseline instructions or vendor external knowledge.
