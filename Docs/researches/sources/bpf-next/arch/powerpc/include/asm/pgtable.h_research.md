# Research: sources/bpf-next/arch/powerpc/include/asm/pgtable.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pgtable.h`
- Purpose: top-level PowerPC page-table API shared by Book3S and non-hash backends.
- Important symbols/config: includes platform pgtable backend, defines `PAGE_KERNEL_EXEC`, `PAGE_AGP`, PFN/PTE helpers, `pte_pfn/pte_pgprot`, cache-update hooks, PTE fragment accessors, vmemmap-on-memory support, and `phys_mem_access_prot`.
- Dependencies/integration: this is the main arch MM header seen by generic kernel memory-management code.
- Risks/study notes: behavior of `update_mmu_cache_range()` is feature-sensitive (`HPTE_TABLE`, radix, e500 hugetlb); many apparently generic helpers actually depend on backend-specific macros defined earlier.
