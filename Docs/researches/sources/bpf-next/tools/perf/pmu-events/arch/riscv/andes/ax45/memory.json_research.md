# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/memory.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/memory.json`
Purpose: AX45 memory-hierarchy event definitions for ILM/DLM, caches, and writeback activity. Key symbols include split access/miss counters for I-cache and D-cache plus load/store-specific D-cache views (`dcache_load_miss`, `dcache_store_miss`). Integration is straightforward perf PMU naming for cache-analysis workflows. Risks/study notes: the table is small and clean, but users need vendor docs to know whether ILM/DLM are tightly coupled memories, scratchpads, or cache-like structures in a given AX45 integration.
