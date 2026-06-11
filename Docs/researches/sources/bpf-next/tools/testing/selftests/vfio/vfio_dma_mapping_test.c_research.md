# Research: sources/bpf-next/tools/testing/selftests/vfio/vfio_dma_mapping_test.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/vfio_dma_mapping_test.c`
Purpose: broad DMA-map/unmap validation across anonymous and hugepage-backed mappings and across all IOMMU modes. Important symbols: `intel_iommu_mapping_get()` scrapes debugfs page-table translations, `dma_map_unmap` checks `to_iova()`, optional page-table level expectations for 4K/2M/1G mappings, and `vfio_dma_map_limit_test` exercises unmap-all and overflow behavior near the top of IOVA space. Integration role: core functional test of the shared IOMMU abstraction and kernel DMA mapping APIs. Risks/study notes: debugfs inspection is Intel-specific and optional; hugepage variants may skip when pages are unavailable.
