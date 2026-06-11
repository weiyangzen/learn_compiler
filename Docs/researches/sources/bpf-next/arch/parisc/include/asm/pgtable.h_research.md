# Research: sources/bpf-next/arch/parisc/include/asm/pgtable.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/pgtable.h`
Main PA page-table contract: geometry, PTE/PxD bit layouts, page protections, TLB purge serialization, cache-update hooks, swap encoding, and helpers for present/young/dirty/write/huge state. It is one of the most ABI-sensitive headers in the subset because TLB miss handlers and asm code depend on exact bit placement and address-encoding rules.
