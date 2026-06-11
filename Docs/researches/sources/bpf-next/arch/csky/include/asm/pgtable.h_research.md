# Research: sources/bpf-next/arch/csky/include/asm/pgtable.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/pgtable.h`
Defines the C-SKY two-level MMU interface: PGD/PTE sizing, page-protection encodings, swap entry conversion, and low-level `pte_*`/`pmd_*` helpers. Key symbols are `PGDIR_SHIFT`, `USER_PTRS_PER_PGD`, `PAGE_*` protections, `_PAGE_BASE`, `set_pte`, `set_pmd`, `pte_modify`, `pgprot_noncached`, and `update_mmu_cache_range`; dependencies include ABI page-bit definitions plus cache/TLB sync hooks. Integration-wise this is the contract used by `mm/init.c`, `fault.c`, `tlb.c`, and ioremap code; the main risk is that software-emulated access/dirty/present semantics must stay consistent with hardware `VALID`/`DIRTY` bits or faults and permission checks will drift.
