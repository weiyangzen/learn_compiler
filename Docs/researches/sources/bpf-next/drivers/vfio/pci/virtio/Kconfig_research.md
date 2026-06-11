# Research: sources/bpf-next/drivers/vfio/pci/virtio/Kconfig

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/virtio/Kconfig`
- Purpose: defines Kconfig switches for the virtio-specific VFIO PCI driver variant.
- Important configuration: `VIRTIO_VFIO_PCI` depends on `VIRTIO_PCI` and selects `VFIO_PCI_CORE`; `VIRTIO_VFIO_PCI_ADMIN_LEGACY` depends on both `VIRTIO_VFIO_PCI` and `VIRTIO_PCI_ADMIN_LEGACY`, default `y`.
- Integration role: base option enables a migration-capable VFIO driver for virtio VF devices; legacy option layers transitional/legacy I/O emulation on top for supported virtio-net VFs.
- Risks/study notes: help text explicitly warns that migration depends on PF-side virtio extensions and iommufd dirty tracking, so enabling the module does not imply functionality on arbitrary virtio VFs.
