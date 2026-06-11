# Research: sources/bpf-next/arch/sh/mm/pgtable.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/pgtable.c`
- Purpose: page-table slab cache setup and alloc/free helpers.
- Important symbols: `pgd_cachep`, optional `pmd_cachep`, `pgd_ctor()`, `pgtable_cache_init()`, `pgd_alloc/free()`, optional `pud_populate()` and `pmd_alloc_one/free()`.
- Dependencies/integration: constructor copies kernel half of `swapper_pg_dir` into new PGDs.
- Risks/study notes: kernel/user split is encoded by `USER_PTRS_PER_PGD`; ctor zeroes only user portion then clones kernel mappings.
