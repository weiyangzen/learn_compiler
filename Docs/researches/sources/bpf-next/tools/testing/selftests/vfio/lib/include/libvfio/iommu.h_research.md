# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/iommu.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/iommu.h`
Purpose: public interface for VFIO/iommufd DMA mapping support. Important symbols: `iova_t`, `struct iommu_mode`, `struct dma_region`, `struct iommu`, map/unmap/HVA-to-IOVA helpers, `iommu_iova_ranges()`, default mode names, and `FIXTURE_VARIANT_ADD_ALL_IOMMU_MODES`. Integration role: abstraction boundary letting tests run the same logic across legacy VFIO container modes and native/compat iommufd. Risks/study notes: the fixture macro encodes the supported mode list; comments explicitly warn it must stay in sync with implementation.
