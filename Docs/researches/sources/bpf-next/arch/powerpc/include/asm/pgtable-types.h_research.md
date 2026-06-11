# Research: sources/bpf-next/arch/powerpc/include/asm/pgtable-types.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pgtable-types.h`
- Purpose: native-endian page-table entry type definitions for non-BE-special cases and PPC32.
- Important symbols/config: `pte_t/pmd_t/pud_t/pgd_t/pgprot_t`, `__pte`/`pte_val`, PPC85xx 64-bit PGD handling, `real_pte_t`, and PPC64 Book3S `pte_xchg`.
- Dependencies/integration: paired with `page_32.h`/`page.h` and consumed by most page-table code outside the BE-specific path.
- Risks/study notes: `pte_t` becomes a 4-field struct for 8xx 16K pages, so generic code must use accessors; direct assumptions about scalar PTE types are unsafe.
