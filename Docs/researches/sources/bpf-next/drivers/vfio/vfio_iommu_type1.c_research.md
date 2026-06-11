# Research: sources/bpf-next/drivers/vfio/vfio_iommu_type1.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/vfio_iommu_type1.c`
Purpose: the generic VFIO Type1 IOMMU backend for pinning userspace memory, programming IOMMU mappings, managing reserved IOVA ranges, and exposing dirty-page tracking. Important symbols are `vfio_iommu`, `vfio_domain`, `vfio_dma`, `vfio_pfn`, `vfio_dma_do_map()/vfio_dma_do_unmap()`, external pin/unpin helpers, and dirty bitmap logic. Integration is through `vfio_iommu_driver_ops_type1`; it also services emulated-IOMMU devices via `register_device`, `pin_pages`, `unpin_pages`, and `dma_rw`. Risks/study notes: semantics differ materially between v1 and v2 unmap behavior, RLIMIT_MEMLOCK accounting is scattered through multiple fast/slow paths, and overlap between invalidated vaddrs, emulated devices, and dirty tracking is carefully fenced but easy to regress.
