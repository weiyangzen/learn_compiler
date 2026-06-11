# Research: sources/bpf-next/include/linux/generic_pt/iommu.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/generic_pt/iommu.h`
Purpose: IOMMU-facing instantiation of the generic page-table framework, exposing map/unmap/dirty/info/deinit ops and driver callbacks for hardware top-pointer/cache management. Key symbols/configuration: `struct pt_iommu`, `pt_iommu_ops`, `pt_iommu_driver_ops`, `pt_iommu_cfg`, `iommupt_from_domain()`, format-generation macros, and per-format config/HW-info structs. Dependencies/integration: plugs into `iommu_domain`, DMA/IOTLB gather flows, dirty bitmap APIs, NUMA-aware allocations, and optional `CONFIG_IOMMU_PT`. Risks/study notes: locking is explicitly caller-managed via VA-range locking, and dynamic-top support requires atomic HW update via `change_top()` plus a driver-supplied lock; partial-map error unwinding is a core behavior to study in implementation.
