# Research: sources/bpf-next/drivers/iommu/iommu-pages.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/iommu-pages.c`
Purpose: Common allocator/free helpers for IOMMU page-table memory, with accounting and optional incoherent-memory DMA/cache-management support.

Important symbols/configuration: `iommu_alloc_pages_node_sz()`, `iommu_free_pages()`, `iommu_put_pages_list()`, `iommu_pages_start_incoherent[_list]()`, `iommu_pages_stop_incoherent_list()`, and `iommu_pages_free_incoherent()`. `struct ioptdesc` overlays `struct page` storage, enforced by compile-time offset checks.

Dependencies/integration/risks/study notes: Used broadly by IOMMU page-table builders and Intel VT-d code. It updates node/lru stats (`NR_IOMMU_PAGES`, `NR_SECONDARY_PAGETABLE`) and conditionally uses DMA API on non-x86. Biggest risk is the page-overlay design: any `struct page` layout drift or misuse of `ioptdesc` assumptions would be catastrophic.
