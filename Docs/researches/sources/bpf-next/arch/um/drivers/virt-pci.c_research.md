# Research: sources/bpf-next/arch/um/drivers/virt-pci.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/virt-pci.c`
- Purpose: generic UML virtual PCI host bridge. It provides config-space/MMIO mapping through `logic_iomem`, enumerates up to eight virtual devices, and builds a simple MSI parent domain.
- Important symbols: `struct um_pci_device_reg`, `um_pci_device_register()`, `um_pci_device_unregister()`, `um_pci_map_bus()`, `um_pci_map_iomem()`, MSI domain alloc/free callbacks, and the `um_pci_ops`/`um_pci_*_ops`.
- Dependencies/integration: consumed by VFIO and virtio-backed PCI devices via `struct um_pci_ops`; depends on Linux PCI core, IRQ-domain/MSI libraries, and UML `logic_iomem`.
- Risks/study notes: global limits are small (`MAX_DEVICES=8`, `MAX_MSI_VECTORS=32`); BAR mapping walks live PCI resources and hands back per-device callback context via the `resptr[]` trick, so resource sizing and callback correctness are the main study points.
