# Research: sources/bpf-next/arch/x86/mm/pgtable.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/pgtable.c`
Purpose: generic x86 page-table allocation/free helpers plus architecture-specific page-table behaviors for access-bit updates, fixmaps, huge kernel mappings, and shadow-stack-aware write enabling.

Important symbols/configuration:
- Allocation/free wrappers: `pte_alloc_one()`, `___pte_free_tlb()`, `___pmd_free_tlb()`, `___pud_free_tlb()`, `___p4d_free_tlb()`.
- `physical_mask` export under `CONFIG_DYNAMIC_PHYSICAL_MASK`.
- PGD tracking:
  - `pgd_ctor()`, `pgd_dtor()`
  - `pgd_list_add()/del()`
  - `pgd_page_get_mm()`
- PAE-specific preallocation:
  - `PREALLOCATED_PMDS`, `PREALLOCATED_USER_PMDS`
  - `preallocate_pmds()`, `pgd_prepopulate_pmd()`, `pgd_prepopulate_user_pmd()`, `pgd_mop_up_pmds()`
- Top-level lifecycle: `pgd_alloc()`, `pgd_free()`.
- Access/young helpers:
  - `ptep_set_access_flags()`
  - `pmdp_set_access_flags()`, `pudp_set_access_flags()`
  - `ptep_test_and_clear_young()`, `pmdp_test_and_clear_young()`, `pudp_test_and_clear_young()`
  - `ptep_clear_flush_young()` and THP variants.
- Fixmap helpers: `reserve_top_address()`, `__native_set_fixmap()`, `native_set_fixmap()`.
- Huge-vmap support under `CONFIG_HAVE_ARCH_HUGE_VMAP`:
  - `pud_set_huge()`, `pmd_set_huge()`
  - `pud_clear_huge()`, `pmd_clear_huge()`
  - freeing helpers `pud_free_pmd_page()`, `pmd_free_pte_page()`
- Shadow stack aware write helpers: `pte_mkwrite()`, `pmd_mkwrite()`, `arch_check_zapped_*()`.

Dependencies:
- paravirt allocation/release hooks.
- `pgd_list` / `pgd_lock` shared with CPA code.
- MTRR uniformity checks for huge kernel mappings.
- PTI conditional paths in preallocated user PMDs.

Integration role:
- Bridges generic MM code and x86-specific top-level page-table construction, destruction, and specialized kernel mapping operations.

Risks:
- PAE handling is special and easy to misread: top-level updates require flushes and preallocation differs from non-PAE.
- Huge-vmap setup is conservative because MTRRs can override PAT at 4K granularity.
- Some functions assume TLBs were already flushed before freeing page-table pages.

Study notes:
- `pgd_alloc()` is the key control path for new address spaces.
- Cross-check with `set_memory.c` for shared `pgd_list` semantics and with PTI code for user shadow tables.
