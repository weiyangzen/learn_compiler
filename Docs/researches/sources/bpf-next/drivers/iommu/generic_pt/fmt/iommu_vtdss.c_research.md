# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_vtdss.c

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_vtdss.c`
Purpose: concrete instantiation for Intel VT-d second-stage page tables. Important configuration is `PT_FMT vtdss` and supported features for flush range, forced coherence, forced writable behavior, and DMA-incoherent handling. Integration role: packages `vtdss.h` plus the common mapper into exportable VT-d-specific page-table ops. Study note: the selected feature set is notable because it enables software flush handling paths in `iommu_pt.h`.
