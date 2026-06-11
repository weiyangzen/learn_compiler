# Research: sources/bpf-next/drivers/vfio/pci/mlx5/Kconfig

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/pci/mlx5/Kconfig`
- Purpose: config gate for VFIO support for MLX5 PCI devices with migration support.
- Important symbols/config: `MLX5_VFIO_PCI`, depends on `MLX5_CORE`, selects `VFIO_PCI_CORE` and `IOMMUFD_DRIVER`.
- Dependencies/integration: enables the mlx5-specific VFIO PCI driver in this subtree.
- Risks: code is not shown here, but the Kconfig implies hard dependency on the newer iommufd driver model.
- Study notes: this is distinct from generic `vfio-pci`; the explicit `IOMMUFD_DRIVER` selection is a clue about its expected DMA binding model.
