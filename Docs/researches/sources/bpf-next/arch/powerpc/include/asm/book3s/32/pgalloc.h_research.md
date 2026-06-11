# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/32/pgalloc.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/pgalloc.h`
Purpose: Page-table allocation/free helpers for Book3S/32.

Important symbols/configuration: `pgd_alloc/free`, `pmd_populate*`, `pgtable_free`, `pgtable_free_tlb`, `__tlb_remove_table`, `__pte_free_tlb`.

Dependencies: Slab caches `PGT_CACHE(...)`, `pte_fragment_free`, `tlb_remove_table`, and optionally `CONFIG_PPC_BOOK3S_603` for kernel half copy from `swapper_pg_dir`.

Integration role: MM backend wiring Linux page-table allocation onto PowerPC-specific table shapes and fragment logic.

Risks: Encodes shift in low bits of table pointer when queueing TLB frees; consumers must preserve that contract. 603 special-case copies kernel PGD entries on allocation.

Study notes: PMD level is mostly synthetic/no-real-PMD in this model.
