# Research: sources/bpf-next/arch/mips/include/asm/pgtable.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/pgtable.h`
- Purpose: top-level MIPS page-table API tying 32/64-bit geometry, PTE mutation, cache/TLB update hooks, HTW coordination, soft-dirty/hugepage helpers, and pgprot transforms together.
- Key symbols: kernel prot constants (`PAGE_KERNEL*`), `set_pte()`, `pte_clear()`, `set_ptes()`, `pte_{write,dirty,young,...}` families, `pte_modify()`, swap-exclusive helpers, `update_mmu_cache_range()`, transparent hugepage PMD helpers, and `htw_stop()/htw_start()`.
- Dependencies/integration/risk: integrates MM, cache/TLB refill, HTW hardware, hugepages, XPA, and 64-bit-MIPS32 split-PTE handling. Risks cluster around buddy/global-bit handling, ordering (`smp_wmb()`), HTW stop/start balance, and config-specific duplicated logic between split and single-word PTE formats.
