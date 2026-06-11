# Research: sources/bpf-next/mm/debug_vm_pgtable.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/debug_vm_pgtable.c`
Purpose: late-init self-test for architecture page-table helper semantics. It allocates a synthetic `mm_struct`/`vm_area_struct`, page-table levels, and backing pages, then validates generic MM expectations with `WARN_ON()` checks.

Important symbols/configuration:
- `struct pgtable_debug_args` centralizes allocated MM state, page-table pointers, PFNs, swap/migration entries, and fixed aligned PFNs for huge/vmap tests.
- Test groups cover `pte_*`, `pmd_*`, `pud_*`, `p4d_*`, `pgd_*`, swap softleaf/exclusive/migration, HugeTLB, THP, and huge-vmap helpers.
- Major feature gates: `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, `CONFIG_HAVE_ARCH_HUGE_VMAP`, `CONFIG_HUGETLB_PAGE`, `CONFIG_MIGRATION`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`, `CONFIG_NUMA_BALANCING`.
- Entry point is `late_initcall(debug_vm_pgtable)`.

Dependencies/integration:
- Heavily depends on arch-defined page-table primitives from `<linux/pgtable.h>` and `<asm/...>` helpers (`set_pte_at`, `pmd_mkhuge`, `pudp_set_access_flags`, `pmdp_huge_get_and_clear_full`, etc.).
- Uses real kernel MM allocation paths (`mm_alloc`, `{p4d,pud,pmd,pte}_alloc`, `alloc_pages`, `alloc_contig_pages`) and memblock iteration via `for_each_mem_range()`.

Risks:
- Semantics are architecture-sensitive; false positives are possible if helpers/documentation drift.
- Cleanup is nontrivial; `destroy_args()` must mirror partial allocations correctly.
- Some tests intentionally depend on page-cache / dcache behavior (`flush_dcache_page()` for ARM64 `PG_arch_1` handling).

Study notes:
- `init_fixed_pfns()` is worth tracing: it searches usable aligned physical ranges to drive huge/vmap tests without touching arbitrary memory.
- Advanced tests are lock-sensitive and run under proper `pte/pmd/pud` or `page_table_lock`.
- Good file to study expected contracts of helper macros across PTE/PMD/PUD levels.
