# Research: sources/bpf-next/include/uapi/linux/pci.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/pci.h`
Purpose: small PCI UAPI wrapper around core register definitions plus a few userspace-facing helpers. It provides `PCI_DEVFN`/`PCI_SLOT`/`PCI_FUNC`, `/proc/bus/pci` ioctls (`PCIIOC_*`), and `enum pci_hotplug_event`, while depending on `<linux/pci_regs.h>`. Risks/study: the ioctls are legacy and architecture-sensitive, and the compact devfn packing macros are foundational for any user/kernel agreement on BDF encoding.
