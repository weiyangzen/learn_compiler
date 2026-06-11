# Research: sources/bpf-next/drivers/vfio/Kconfig

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/Kconfig`
- Purpose: top-level VFIO configuration menu controlling legacy group/container mode, device cdev mode, noiommu, virqfd, debugfs, and bus-specific subdrivers.
- Important symbols/config: `VFIO`, `VFIO_DEVICE_CDEV`, `VFIO_GROUP`, `VFIO_CONTAINER`, `VFIO_NOIOMMU`, `VFIO_VIRQFD`, `VFIO_DEBUGFS`; notable dependency shaping around `IOMMUFD`, `SPAPR_TCE_IOMMU`, and automatic selection of `VFIO_IOMMU_TYPE1`.
- Dependencies/integration: pulls in sub-Kconfigs for PCI, platform, mdev, fsl-mc, and cdx; determines whether the core builds legacy `/dev/vfio/vfio`, group nodes, or the newer `/dev/vfio/devices/vfioX`.
- Risks: config combinations materially change user ABI paths and available security models; `VFIO_NOIOMMU` explicitly enables insecure operation and taints the kernel.
- Study notes: read this before the code; it explains why `container.c`, `group.c`, and `device_cdev.c` may or may not be present in a given build.
