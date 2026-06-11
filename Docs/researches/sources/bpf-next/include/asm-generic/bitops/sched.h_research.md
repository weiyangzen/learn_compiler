# Research: sources/bpf-next/include/asm-generic/bitops/sched.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/sched.h`
- Purpose: optimized helper for scheduler bitmaps with exactly one of 100 bits guaranteed clear/set per documented usage.
- Key symbols/config: `sched_find_first_bit()` with specialized 64-bit and 32-bit layouts using `__ffs()`.
- Dependencies/integration: depends on `BITS_PER_LONG` and `__ffs`; used in scheduler affinity/bitmap scanning hot paths.
- Risks/study notes: assumes at least one relevant bit is present in the first 100 bits; wrong bitmap shape would make the final `__ffs()` unsafe.
