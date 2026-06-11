# Research: sources/bpf-next/drivers/iommu/iommu-priv.h

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/iommu-priv.h`
Purpose: Internal IOMMU subsystem helper declarations shared across core code and drivers.

Important symbols/configuration: `dev_iommu_ops()`, attach-handle APIs, fwspec helpers, optional `iommufd_sw_msi()`, and debug-pagealloc hook wrappers `iommu_debug_map/unmap_*()` gated by `CONFIG_IOMMU_DEBUG_PAGEALLOC`.

Dependencies/integration/risks/study notes: This is glue, not an implementation unit. The inline `dev_iommu_ops()` assumes `iommu_probe_device()` already succeeded, so misuse outside internal paths would be unsafe. Useful as a map of subsystem-private services and compile-time feature boundaries.
