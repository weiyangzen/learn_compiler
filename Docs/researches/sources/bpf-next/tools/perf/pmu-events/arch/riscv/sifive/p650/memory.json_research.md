# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/memory.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/sifive/p650/memory.json`
Purpose: P650 cache and translation event table with the richest SiFive memory subset shown here. Important symbols extend the p550 set with `ITLB_MULTI_HIT` and `DTLB_MULTI_HIT` in addition to UTLB and PTE-cache hit/miss counters. Integration role is detailed MMU/cache profiling on P650. Risks/study notes: multi-hit events imply pathologies not explained locally, so interpretation requires vendor PMU documentation.
