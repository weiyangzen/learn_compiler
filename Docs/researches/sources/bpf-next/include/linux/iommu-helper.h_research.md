# Research: sources/bpf-next/include/linux/iommu-helper.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iommu-helper.h`
- Purpose: small helper utilities for IOMMU aperture math and bitmap allocation.
- Important symbols/config: `iommu_device_max_index()`, `iommu_is_span_boundary()`, `iommu_num_pages()`, plus extern `iommu_area_alloc()`.
- Dependencies/integration/risks/study notes: depends on generic math/log2 helpers. The most important risk is boundary/alignment reasoning: `iommu_is_span_boundary()` requires power-of-two `boundary_size` and `iommu_num_pages()` assumes page-size alignment math based on `io_page_size`.
