# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_x86_64.c

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_x86_64.c`
Purpose: concrete instantiation for x86_64-style 4/5-level page tables used by IOMMU users. Important configuration is `PT_FMT x86_64` with features for sign extension, flush range, no-gap flushes, AMD encrypted tables, and DMA incoherence. Integration role: emits x86_64-specific generic PT ops reused by IOMMU drivers such as Intel and AMD. Study note: support for AMD encryption is a format feature even though the topology is “x86_64”.
