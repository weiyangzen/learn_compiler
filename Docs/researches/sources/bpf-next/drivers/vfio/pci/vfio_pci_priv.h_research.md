# Research: sources/bpf-next/drivers/vfio/pci/vfio_pci_priv.h

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_priv.h`
- Purpose: private header tying the VFIO PCI core split files together and providing config-dependent stubs.
- Important symbols: special config-map tags `PCI_CAP_ID_INVALID` and `PCI_CAP_ID_INVALID_VIRT`; ioeventfd cap `VFIO_PCI_IOEVENTFD_MAX`; `struct vfio_pci_ioeventfd`; declarations for config, rdwr, IRQ, PM, IGD, zdev, and dma-buf helpers.
- Configuration role: `#ifdef CONFIG_VFIO_PCI_VGA`, `CONFIG_VFIO_PCI_IGD`, `CONFIG_VFIO_PCI_ZDEV_KVM`, and `CONFIG_VFIO_PCI_DMABUF` decide whether subsystems are compiled in or replaced with inline `-EINVAL`/`-ENODEV`/`-ENOTTY` fallbacks.
- Integration: central contract between `vfio_pci_core.c` and helper translation units; also exposes `vfio_pci_core_feature_dma_buf()` and `vfio_pci_zdev_*()` hooks used only when optional backends are enabled.
- Risks/study notes: the inline stubs make feature availability entirely Kconfig-driven, so call sites often treat `-ENODEV`/`-ENOTTY` as “feature absent” rather than “runtime failure.”
