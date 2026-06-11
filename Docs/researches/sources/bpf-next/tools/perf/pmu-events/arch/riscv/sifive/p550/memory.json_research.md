# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/memory.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p550/memory.json`
Purpose: P550 memory and translation event table with more MMU detail than generic Bullet. Important symbols include the usual cache/TLB misses plus `UTLB_HIT`, `PTE_CACHE_MISS`, and `PTE_CACHE_HIT`. Integration role is to expose translation-cache behavior directly in perf. Risks/study notes: hit and miss counters invite ratio metrics, but no local metric file is provided here.
