# Research: sources/bpf-next/arch/sparc/mm/Makefile

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/Makefile`
Build manifest for SPARC MM sources. It selects `fault_$(BITS).o` and `init_$(BITS).o` universally, adds 64-bit-only `ultra.o/tlb.o/tsb.o`, 32-bit SRMMU/IOMMU/cache-MMU files, optional `hugetlbpage.o`, and optional `execmem.o`.

This file is the architecture MM composition map. It is useful for scoping platform splits: sparc32 gets many hardware-specific MMU backends, while sparc64 concentrates logic in `init_64.c`, TLB/TSB code, and hugepage support.
