# Research: sources/bpf-next/arch/powerpc/sysdev/dart_iommu.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/dart_iommu.c`
Implements the DART IOMMU for Apple/IBM U3/U4: table allocation, cache synchronization, TLB invalidation, IOMMU table ops, PCI DMA attachment, optional U4 bypass, and suspend restore. Key symbols are `dart_build()`, `dart_free()`, `dart_tlb_invalidate_*()`, and `iommu_init_early_dart()`; risks include hard panic paths on allocation/flush failures and chipset-specific bypass rules.
