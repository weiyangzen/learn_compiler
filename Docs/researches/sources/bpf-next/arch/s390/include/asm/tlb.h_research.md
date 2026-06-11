# Research: sources/bpf-next/arch/s390/include/asm/tlb.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/tlb.h`
s390-specific `mmu_gather` integration describing the strict invalidate-then-update rule for active page tables and providing table/page free helpers. It depends on `tlbflush.h` and generic TLB code; the notable design point is that s390 does not delay rmap removal here and marks mm/context state so lazy flush can happen later.
