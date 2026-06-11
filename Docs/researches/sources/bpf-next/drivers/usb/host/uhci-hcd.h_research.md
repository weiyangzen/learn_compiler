# Research: sources/bpf-next/drivers/usb/host/uhci-hcd.h

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/uhci-hcd.h`
Primary UHCI internal contract: register definitions, pointer/tag encoding, TD/QH layouts, root-hub states, `struct uhci_hcd`, `struct urb_priv`, and all register/endian accessor helpers for PCI, generic MMIO, big-endian descriptors, and Aspeed remapped registers. This header is central to every UHCI source file and encodes important invariants such as 1024-frame scheduling, skeleton QH topology, QH states, FSBR timing, and wait timeouts. Study notes: `qh->element`/`td->status` use READ_ONCE-style access due to HC races, `CONFIG_USB_UHCI_SUPPORT_NON_PCI_HC` heavily changes accessor behavior, and risks cluster around cross-platform register semantics and descriptor endianness.
