# Research: sources/bpf-next/drivers/vfio/pci/virtio/Makefile

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/virtio/Makefile`
- Purpose: build rules for the virtio VFIO PCI module.
- Important configuration: always builds `main.o` and `migrate.o` under `CONFIG_VIRTIO_VFIO_PCI`; conditionally adds `legacy_io.o` when `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY` is enabled.
- Integration role: reflects the source split between generic probe/registration, migration backend, and optional legacy I/O emulation.
- Study notes: no hidden build indirection; migration support is unconditional inside the module, legacy I/O is the only optional object.
