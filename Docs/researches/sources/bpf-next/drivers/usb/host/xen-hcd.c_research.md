# Research: sources/bpf-next/drivers/usb/host/xen-hcd.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/xen-hcd.c`
Xen virtual USB host controller frontend implementing both USB1.1 and USB2 HCDs over Xen ring protocols. `struct xenhcd_info` tracks virtual root-hub state, URB queues, timer actions, grant mappings, event-channel IRQs, and request shadows; main paths are ring setup/backend negotiation, URB submission/unlink (`xenhcd_submit_urb`, `xenhcd_unlink_urb`), response processing, grant cleanup, virtual hub control, and Xenbus state transitions. Dependencies are Xenbus, grant-table, event-channel, and `xen/interface/io/usbif.h`; risks include protocol desync setting a sticky `error` state, grant/reference lifetime bugs, ring-full deferral behavior, and a software-only root-hub model whose timing/state is independent from physical HC semantics.
