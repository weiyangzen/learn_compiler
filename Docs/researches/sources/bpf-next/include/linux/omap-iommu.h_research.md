# Research: sources/bpf-next/include/linux/omap-iommu.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/omap-iommu.h`
- Minimal OMAP-specific IOMMU save/restore and domain activation API.
- Important symbols/config: `omap_iommu_save_ctx()`, `omap_iommu_restore_ctx()`, `omap_iommu_domain_deactivate()`, `omap_iommu_domain_activate()`. Real behavior is gated by `CONFIG_OMAP_IOMMU`.
- Dependencies/integration: hooks platform PM/state transitions and domain lifecycle into the generic IOMMU layer.
- Risks/study notes: stubs return `-ENODEV` for domain activation calls, so consumers must be robust to the platform feature being compiled out.
