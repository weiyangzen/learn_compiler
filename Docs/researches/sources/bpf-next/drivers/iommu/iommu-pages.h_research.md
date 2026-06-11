# Research: sources/bpf-next/drivers/iommu/iommu-pages.h

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/iommu-pages.h`
Purpose: Public interface and inline helpers for the IOMMU page-table allocator/incoherent handling layer.

Important symbols/configuration: `struct ioptdesc`, conversion helpers `folio_ioptdesc()`/`virt_to_ioptdesc()`, list helpers, `iommu_alloc_pages_sz()`, and arch split on `IOMMU_PAGES_USE_DMA_API` with x86 cache-flush stubs versus DMA-based declarations elsewhere.

Dependencies/integration/risks/study notes: This header documents the overlay contract with `struct page` and exposes list-based ownership patterns that callers must respect. The x86/non-x86 split is operationally important because incoherent cleanup behaves differently. Study together with `iommu-pages.c` before reusing the allocator.
