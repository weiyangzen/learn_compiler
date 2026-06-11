# Research: sources/bpf-next/arch/s390/include/asm/pci_dma.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pci_dma.h`
Defines zPCI I/O translation-anchor/table/page-table format constants used by the s390 IOMMU path. Important pieces are IOTA data types and flags, region/segment/page table geometry, valid/protected bits, and `struct zpci_iommu_ctrs` for mapping/RPCIT counters. Integration is with DMA address translation and refresh operations; risk is heavy hardware-format coupling and multiple table-size/shift constants that must stay mutually consistent.
