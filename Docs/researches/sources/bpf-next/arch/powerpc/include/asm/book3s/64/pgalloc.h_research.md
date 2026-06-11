# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/pgalloc.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/pgalloc.h`
Purpose: 64-bit Book3S page-table allocation/free helpers for both radix and hash modes.

Important symbols/configuration: `radix__pgd_alloc/free`, generic `pgd_alloc/free`, `pud_alloc_one`, `pmd_alloc_one`, `pmd_populate*`, `pgtable_free_tlb`, `update_page_count`, `vmemmap_backing`.

Dependencies: Slab/page allocators, kmemleak, fragment allocators, mode checks via `radix_enabled()`.

Integration role: Implements architecture-specific table allocation policy, including radix large PGD allocation, hash slab caches, fragment-based PMD/PTE allocation, and kmemleak suppression for encoded table pointers.

Risks: Some tables may come from reserved early-boot pages and need special free paths. Cache-sharing/zeroing with hugetlb and 64K pages is explicitly called out.

Study notes: Many branches exist solely because page-table pointer encodings differ between radix and hash.
