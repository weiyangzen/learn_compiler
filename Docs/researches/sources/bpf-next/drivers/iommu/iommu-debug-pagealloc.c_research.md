# Research: sources/bpf-next/drivers/iommu/iommu-debug-pagealloc.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/iommu-debug-pagealloc.c`
Purpose: Optional page-allocation sanitizer for IOMMU mappings that refcounts mapped physical pages via `page_ext` metadata and warns on leaked mappings.

Important symbols/configuration: Static key `iommu_debug_initialized`, `struct iommu_debug_metadata`, `page_iommu_debug_ops`, map/unmap hooks `__iommu_debug_map()`, `__iommu_debug_unmap_begin()`, `__iommu_debug_unmap_end()`, leak checker `__iommu_debug_check_unmapped()`, and early param `iommu.debug_pagealloc`.

Dependencies/integration/risks/study notes: Depends on page_ext/page_owner infrastructure and generic IOMMU debug hook calls from elsewhere. It intentionally tracks at the smallest supported IOMMU page size, not CPU page size, to make map/unmap accounting stable. Overhead is explicit; main risk is false positives if callers’ map/unmap flows bypass the hooks or use inconsistent unmap sequencing.
