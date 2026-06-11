# Research: sources/bpf-next/drivers/usb/Kconfig

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/Kconfig`
- Purpose: top-level USB subsystem configuration menu for host, dual-role, gadget, PHY, Type-C, and related USB support.
- Important symbols/config: `USB_SUPPORT`, `USB`, `USB_PCI`, `USB_PCI_AMD`, endian capability booleans for OHCI/EHCI/UHCI, and a large set of `source` inclusions for subtrees.
- Dependencies/integration: `USB_SUPPORT` gates the whole menu; `USB` selects `GENERIC_ALLOCATOR`, `USB_COMMON`, and `NLS`; submenus pull in host/core/class/storage/atm/gadget/typec/roles configs.
- Risks/study notes: build topology depends heavily on nested `if USB_SUPPORT` and `if USB`; `USB_PCI` allows non-PCI host-controller builds on SoCs; this file is the feature-entry map for the entire `drivers/usb` tree.
