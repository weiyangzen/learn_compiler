# Research: sources/bpf-next/drivers/vfio/pci/vfio_pci_zdev.c

Source group: `group-003471-4191aae156a1`
Grouped report: `Docs/researches/groups/group-003471-4191aae156a1_research.md`

## `sources/bpf-next/drivers/vfio/pci/vfio_pci_zdev.c`
- Purpose: s390 zPCI-specific VFIO augmentation, mainly exposing extra device-info capabilities and KVM registration hooks.
- Important symbols: capability builders `zpci_base_cap()`, `zpci_group_cap()`, `zpci_util_cap()`, `zpci_pfip_cap()`; exported integration hooks `vfio_pci_info_zdev_add_caps()`, `vfio_pci_zdev_open_device()`, `vfio_pci_zdev_close_device()`.
- Integration role: `vfio_pci_core_ioctl_get_info()` asks this file to append zPCI capabilities when `to_zpci(pdev)` succeeds; core enable/disable call open/close hooks to register/unregister with `zpci_kvm_hook` if a KVM is attached.
- Dependencies: s390-only headers and types (`struct zpci_dev`, CLP constants, `vfio_zdev.h`, `kvm_host.h`); gated by `CONFIG_VFIO_PCI_ZDEV_KVM` in the private header.
- Risks/study notes: minimal logic, but all data is architecture-specific ABI; capability versions are explicit and likely user-visible, so changes here are migration/uAPI sensitive.
