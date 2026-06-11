# Research: sources/bpf-next/drivers/vdpa/Kconfig

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/Kconfig`
Top-level vDPA configuration menu defining which drivers/subsystems build: simulators, userspace (`VDPA_USER`), PCI bridge drivers, and vendor-specific backends. This file is the build-time dependency map: notable constraints are `VDPA` depending on `NET`, `OCTEONEP_VDPA` being module-only (`depends on m`), and several `select` relationships pulling in `VHOST_RING`, `VHOST_IOTLB`, `IOMMU_IOVA`, or virtio PCI helper libraries. Study notes: `MLX5_VDPA` is a hidden support bool used by `MLX5_VDPA_NET`, and `SNET_VDPA` has an explicit HWMON/module-compatibility comment block.
