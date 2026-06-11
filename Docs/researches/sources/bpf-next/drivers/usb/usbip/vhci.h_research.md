# Research: sources/bpf-next/drivers/usb/usbip/vhci.h

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/vhci.h`
- Purpose: shared structures and sizing constants for the USB/IP virtual host controller (client side).
- Important symbols: `struct vhci_device` for one remote attachment, `struct vhci_priv` and `struct vhci_unlink` for pending URBs/unlinks, `struct vhci_hcd` for one USB2 or USB3 virtual root hub, `VHCI_HC_PORTS`, `VHCI_PORTS`, `VHCI_NR_HCS`.
- Dependencies: USB HCD APIs, `usbip_common.h`.
- Integration role: defines the client-side object graph used across `vhci_hcd.c`, `vhci_rx.c`, `vhci_tx.c`, and sysfs code.
- Risks: port indexing is subtle: each controller has two hubs and `rhport` is 0-based inside a given hub, while user-facing port numbers span both hubs and all controllers.
- Study notes: `vdev_to_vhci_hcd()` depends on `vdev->rhport` pointer arithmetic, so `rhport` must be initialized before such conversions are used.
