# Research: sources/bpf-next/arch/mips/include/asm/r4kcache.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/r4kcache.h`
- Purpose: low-level inline cache-operation primitives and generated blast/flush helpers for R4K-style caches, including protected EVA/user-space variants.
- Key symbols: `_cache_op`, `cache_op`, `protected_cache_op`, per-line helpers, large macro generators `__BUILD_BLAST_CACHE`, `__BUILD_BLAST_CACHE_RANGE`, `__BUILD_BLAST_USER_CACHE`, and exported function pointers `r4k_blast_dcache/icache`.
- Dependencies/integration/risk: depends on cache op encodings, ISA level macros, CPU type quirks, EVA, exception-table fixups, and current CPU cache geometry. Risks are hardware-specific: wrong op/addressing can fault or corrupt coherence, and several comments document CPU-specific deviations such as Loongson and R10000 behavior.
