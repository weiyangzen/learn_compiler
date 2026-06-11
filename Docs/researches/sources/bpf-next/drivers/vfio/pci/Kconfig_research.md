# Research: sources/bpf-next/drivers/vfio/pci/Kconfig

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/pci/Kconfig`
- Purpose: configuration menu for VFIO PCI core and PCI-specific variant drivers.
- Important symbols/config: `VFIO_PCI_CORE`, generic `VFIO_PCI`, optional `VFIO_PCI_VGA`, `VFIO_PCI_IGD`, `VFIO_PCI_ZDEV_KVM`, auto `VFIO_PCI_DMABUF`; submenus for mlx5, ISM, HiSilicon, pds, virtio, nvgrace-gpu, qat, xe.
- Dependencies/integration: `VFIO_PCI_CORE` selects `VFIO_VIRQFD` and `IRQ_BYPASS_MANAGER`; variant drivers generally select the core.
- Risks: feature availability differs substantially across arches (`S390`, `X86`) and device families.
- Study notes: read this before variant driver code to know whether a feature is generic PCI VFIO or device-family-specific.
