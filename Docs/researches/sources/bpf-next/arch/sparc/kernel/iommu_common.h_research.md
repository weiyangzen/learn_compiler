# Research: sources/bpf-next/arch/sparc/kernel/iommu_common.h

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/iommu_common.h`
Purpose: shared constants and tiny helpers for sparc64 IOMMU code. Important symbols: `IO_PAGE_*`, `IO_TSB_*`, `IOMMU_PAGE_SHIFT`, `SG_ENT_PHYS_ADDRESS()`, `is_span_boundary()`. Dependencies: scatterlist and generic `iommu-helper` APIs. Integration role: normalizes page size and segment-boundary checks between IOMMU backends and allocators. Risks/study notes: `SG_ENT_PHYS_ADDRESS()` assumes `sg_virt()` is valid for these users; boundary checks are central to DMA hardware correctness.
