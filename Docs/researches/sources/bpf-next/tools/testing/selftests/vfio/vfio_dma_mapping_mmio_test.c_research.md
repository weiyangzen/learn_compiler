# Research: sources/bpf-next/tools/testing/selftests/vfio/vfio_dma_mapping_mmio_test.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/vfio_dma_mapping_mmio_test.c`
Purpose: tests whether VFIO/iommufd can DMA-map PCI BAR mmaps. Important symbols: `largest_mapped_bar()` chooses the biggest BAR with both read/write and mmap support; fixture runs across all IOMMU modes; `do_mmio_map_test()` expects success for legacy VFIO type1/type1v2 and failure for native/compat iommufd modes. Integration role: probes an MMIO-mapping corner case distinct from anonymous-memory DMA. Risks/study notes: comments explicitly note compat behavior is expected to change once support lands, so some “failure is success” assertions are temporary.
