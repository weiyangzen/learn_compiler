# Research: sources/bpf-next/include/linux/iommu-debug-pagealloc.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iommu-debug-pagealloc.h`
- Purpose: optional debug-pagealloc sanitizer hook for IOMMU mappings.
- Important symbols/config: under `CONFIG_IOMMU_DEBUG_PAGEALLOC`, declares static key `iommu_debug_initialized`, page extension ops `page_iommu_debug_ops`, and wrapper `iommu_debug_check_unmapped()` that conditionally calls `__iommu_debug_check_unmapped()`.
- Dependencies/integration/risks/study notes: integration is lightweight: callers can always invoke `iommu_debug_check_unmapped()`, and it becomes free/no-op when disabled. The static key keeps runtime overhead low once compiled in.
