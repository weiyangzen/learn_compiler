# Research: sources/bpf-next/arch/um/drivers/virt-pci.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/virt-pci.h`
- Purpose: abstract interface for virtual PCI devices in UML.
- Important symbols: `struct um_pci_device`, `struct um_pci_ops`, and registration APIs for normal and platform devices.
- Dependencies/integration: implemented by `virt-pci.c`, used by VFIO and virtio PCI emulation.
- Risks/study notes: BAR callbacks are byte/word/dword/qword plus bulk copy/set, so backend implementations must stay consistent across all access paths.
