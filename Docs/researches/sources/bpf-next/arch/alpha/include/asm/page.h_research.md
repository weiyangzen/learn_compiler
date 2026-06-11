# Research: sources/bpf-next/arch/alpha/include/asm/page.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/page.h`
Purpose: basic page types, page-offset constants, and physical/virtual conversion macros. Key symbols: `pte_t/pmd_t/pgd_t/pgprot_t`, `PAGE_OFFSET`, `__pa/__va`, `virt_to_page`, `virt_addr_valid`. Depends on `vdso/page.h`, memory-model generics, and optional strict typechecks. Risks/study: `PAGE_OFFSET` differs with `USE_48_BIT_KSEG`, influencing all address arithmetic.
