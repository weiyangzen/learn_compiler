# Research: sources/bpf-next/include/asm-generic/pgalloc.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/pgalloc.h`
- Purpose: generic page-table allocation/free helpers for all page-table levels.
- Key symbols/config: `GFP_PGTABLE_*`, `pte_alloc_one*`, `pmd_alloc_one`, `pud_alloc_one`, `p4d_alloc_one`, `__pgd_alloc`, and matching frees; active under `CONFIG_MMU`, with many `__HAVE_ARCH_*` overrides.
- Dependencies/integration: depends on `ptdesc`/pagetable allocator APIs, constructors/destructors, `init_mm`, folded-level helpers, and allocation hooks.
- Risks/study notes: page-table object lifecycle is subtle and constructor-dependent; kernel-vs-user allocation flags and folded-level conditions are the main study points.
