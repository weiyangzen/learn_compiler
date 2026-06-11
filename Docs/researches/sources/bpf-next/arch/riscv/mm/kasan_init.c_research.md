# Research: sources/bpf-next/arch/riscv/mm/kasan_init.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/mm/kasan_init.c`
- Purpose and integration: early and final KASAN shadow mapping setup for RISC-V, including temporary early shadow, shallow vmalloc shadow population, and transition from early to final page tables.
- Key symbols/config/deps/risks: `kasan_early_populate_*`, `kasan_populate_*`, `create_tmp_mapping()`, `kasan_early_init()`, and `kasan_init()` manipulate page tables directly using `pt_ops` and memblock allocations. Study the page-table-level special casing for sv39/sv48/sv57 and the temporary mapping swap; this is boot-critical and architecture-specific.
