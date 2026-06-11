# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_iommu.h

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_iommu.h`
Compile-time shim for Exynos IOMMU presence. When `CONFIG_EXYNOS_IOMMU` is enabled, `exynos_is_iommu_available()` checks `dev_iommu_priv_get(dev) != NULL`; otherwise it is a constant `false`. Integration role is keeping IOMMU probing logic inline and branch-free for callers; risk is minimal, but it only answers “driver-private IOMMU state present,” not broader DMA reachability.
