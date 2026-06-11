# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/pgalloc.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/pgalloc.h`
- Purpose: shared non-hash page-table allocation/free layer above 32/64-bit specializations.
- Important symbols/config: `pgd_alloc/free`, `pgtable_free[_tlb]`, `__tlb_remove_table`, `__pte_free_tlb`, plus 8xx-specific copying of kernel PGD slots from `swapper_pg_dir`.
- Dependencies/integration: sits between generic MM teardown and arch-specific slab/fragment allocation; includes either `nohash/64/pgalloc.h` or `nohash/32/pgalloc.h`.
- Risks/study notes: low bits of stored table pointers are overloaded with index-size metadata for deferred free; that encoding assumes sufficient alignment.
