# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/memory.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/openhwgroup/cva6/memory.json`
Purpose: CVA6 cache/TLB access and miss counters. Key symbols cover L1 I/D cache misses and accesses, D-cache line eviction, and ITLB misses/flushes. Integration role is standard memory profiling for this core family. Risks/study notes: the file has only eight entries, so data-side TLB flushes or richer hierarchy views are absent from the visible subset.
