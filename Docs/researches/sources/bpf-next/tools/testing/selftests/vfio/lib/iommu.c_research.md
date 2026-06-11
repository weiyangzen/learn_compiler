# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/iommu.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/iommu.c`
Purpose: implementation of the IOMMU abstraction over VFIO type1/type1v2 and iommufd modes. Important symbols: `iommu_modes[]`, `iommu_init()/cleanup()`, map/unmap paths for VFIO vs iommufd, HVA-to-IOVA lookup via tracked `dma_regions`, capability-chain parsing for VFIO IOVA ranges, native iommufd range query, and `iommufd_ioas_alloc()`. Integration role: foundational DMA mapping layer for every VFIO test and for `to_iova()` conversions used by device drivers. Risks/study notes: container/IOMMU-type setup intentionally tolerates concurrent `VFIO_SET_IOMMU`; capability parsing asserts against cycles and malformed sizes, so corrupted kernel responses fail loudly.
