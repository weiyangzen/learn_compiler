# Research: sources/bpf-next/drivers/vfio/pci/Makefile

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/pci/Makefile`
- Purpose: Kbuild manifest for VFIO PCI core and PCI variant subdrivers.
- Important symbols/config: `vfio-pci-core-y`, optional zdev/dmabuf objects, generic `vfio-pci`, and subdirectory object inclusion for mlx5/ism/hisilicon/etc.
- Dependencies/integration: separates reusable PCI core from vendor/arch-specific wrappers.
- Risks: build configuration strongly determines which specialized driver overrides the generic VFIO PCI path.
- Study notes: useful for understanding that the variant drivers here layer on top of `vfio_pci_core`.
