# Research: sources/bpf-next/arch/x86/include/asm/pgtable-3level_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable-3level_types.h`
Defines PAE types with split low/high words in `pte_t` and `pmd_t`, plus geometry (`PGDIR_SHIFT=30`, `PMD_SHIFT=21`, `PTRS_PER_PTE=512`) and `MAX_POSSIBLE_PHYSMEM_BITS=36`. Integration role: layout foundation for PAE-specific code and atomic 64-bit page-table updates on 32-bit kernels.
