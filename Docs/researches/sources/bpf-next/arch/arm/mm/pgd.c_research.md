# Research: sources/bpf-next/arch/arm/mm/pgd.c

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/pgd.c`
- Purpose: ARM PGD allocation/free logic, including kernel half cloning and low-vector bootstrap mappings.
- Key symbols/config: `pgd_alloc()`, `pgd_free()`, `_pgd_alloc/_pgd_free` differ under `CONFIG_ARM_LPAE`. Low-vector handling depends on `vectors_high()`, and LPAE path preallocates module/pkmap PMDs.
- Dependencies/integration: Uses generic page-table allocators (`p4d_alloc`, `pud_alloc`, `pmd_alloc`, `pte_alloc_map`) plus ARM cache maintenance (`clean_dcache_area`) and domain bits on non-LPAE.
- Risks/study notes: Error paths manually unwind multiple levels and adjust mm counters, so leaks/counter skew are the main maintenance hazard. The first-page vector mapping is ARM-specific and easy to miss when tracing user PGD setup.
