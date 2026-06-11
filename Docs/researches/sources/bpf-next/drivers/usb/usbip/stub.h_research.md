# Research: sources/bpf-next/drivers/usb/usbip/stub.h

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/stub.h`
- Purpose: shared data structures and interfaces for the USB/IP host-side exporter (“stub”) implementation.
- Important symbols: `struct stub_device` wraps a physical `usb_device`, common `usbip_device`, URB bookkeeping lists, unlink queues, and tx waitqueue; `struct stub_priv` stores one remote submit request’s state, including split-SG support; `struct bus_id_priv` tracks sysfs-exportable bus IDs.
- Dependencies: USB core, list/spinlock/waitqueue infrastructure, `usbip_common.h`.
- Integration role: defines the contract among `stub_dev.c`, `stub_main.c`, `stub_rx.c`, and `stub_tx.c`.
- Risks: comments make clear that `stub_priv` must always live on exactly one list under `priv_lock`; violating that invariant would corrupt cleanup and tx paths.
- Study notes: bus ID statuses (`OTHER`, `REMOV`, `ADDED`, `ALLOC`) drive whether `stub_probe()` claims a device and whether userspace-visible matching state survives disconnect/rebind.
