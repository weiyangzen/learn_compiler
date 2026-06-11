# Research: sources/bpf-next/arch/powerpc/mm/kasan/8xx.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/kasan/8xx.c`
- Purpose: 8xx-specific KASAN shadow population, with large 8M/512K huge mappings where possible.
- Important symbols/config: `kasan_init_shadow_8M()`, `kasan_init_region()`.
- Dependencies/integration: uses `memblock`, PowerPC page-table helpers, early shadow tables, and kernel TLB flushes.
- Risks: mixed huge/non-huge shadow mappings depend on alignment; the code mutates PMD/PTE state directly and assumes early tables still point to shared KASAN placeholders.
- Study notes: this is an optimization layer on top of generic 32-bit KASAN init logic.
