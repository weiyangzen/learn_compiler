# Research: sources/bpf-next/arch/hexagon/include/asm/pgtable.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/pgtable.h`
Purpose: main Hexagon PTE/PGD layout and manipulation API. Key items: maps VM MMU bits into `_PAGE_*`, fixes `PGDIR_SHIFT=22`, computes `PTRS_PER_PTE` from configured page size, defines protection constants (`PAGE_NONE`, `PAGE_SHARED`, `PAGE_KERNEL`), PTE/PMD clear/present helpers, swap encoding/decoding, and `set_pte()` with executable-user icache syncing. Dependencies/integration: builds on `asm/page.h`, `asm/vm_mmu.h`, generic no-PMD tables, `sync_icache_dcache()`, and Linux swap/TLB/MM layers. Risks/study: comments note incomplete hugetlb support; swap encoding steals low bits and assumes no permission bits in swap entries; `pte_modify()` masks with `PAGE_MASK`, so protection bits must stay outside physical address bits.
