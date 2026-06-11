# Research: sources/bpf-next/drivers/hid/usbhid/usbhid.h

Source group: `group-001872-3576bdbbf8a8`
Grouped report: `Docs/researches/groups/group-001872-3576bdbbf8a8_research.md`

## `sources/bpf-next/drivers/hid/usbhid/usbhid.h`
Purpose: internal USB HID header defining the `usbhid_device` transport state and a small API shared by USB HID drivers.

Important symbols/configuration: `usbhid_init_reports()` and `usbhid_find_interface()` are the visible helpers. `struct usbhid_device` holds USB interface metadata, input/control/output URBs and DMA buffers, software FIFOs, retry/reset state, and I/O flags. The bit index constants (`HID_CTRL_RUNNING`, `HID_OPENED`, `HID_IN_POLLING`, etc.) define the transport state machine.

Dependencies/integration: This is the shared transport-facing layer between HID core and USB-specific drivers like `hiddev.c`. It depends on USB, HID FIFO types, timers, workqueues, waitqueues, and input infrastructure.

Risks: The `iofl` flags are numeric bit positions, not masks, so callers must consistently use bitops. Because this header exposes transport internals, changes here can ripple widely across USB HID driver code. The `hid_to_usb_dev()` macro assumes the device-parent layout used by HID-over-USB.

Study notes: Treat this file as the map for USB HID runtime state rather than behavior; the real control/data path logic lives elsewhere, but this struct explains what state those paths mutate.
