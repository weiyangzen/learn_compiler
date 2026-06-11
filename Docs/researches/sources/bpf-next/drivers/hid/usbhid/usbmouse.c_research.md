# Research: sources/bpf-next/drivers/hid/usbhid/usbmouse.c

Source group: `group-001872-3576bdbbf8a8`
Grouped report: `Docs/researches/groups/group-001872-3576bdbbf8a8_research.md`

## `sources/bpf-next/drivers/hid/usbhid/usbmouse.c`
Purpose: minimal USB HID Boot Protocol mouse driver that decodes a fixed boot mouse packet into Linux input button and relative-motion events.

Important symbols/configuration: `struct usb_mouse` holds device strings, input device, interrupt URB, and an 8-byte coherent data buffer. `usb_mouse_irq()` interprets `data[0]` button bits plus `REL_X`, `REL_Y`, and `REL_WHEEL` from bytes 1..3. Probe validates a single interrupt-IN endpoint, allocates the buffer/URB, sets input capability bits, and registers the device.

Dependencies/integration: Uses USB input helpers, coherent DMA, and the input subsystem. Matching is boot-protocol mouse only via `USB_INTERFACE_INFO(..., BOOT, MOUSE)`.

Risks: Like `usbkbd.c`, this is rigidly tied to the boot packet layout and ignores extended HID mouse features. Error unwinding is manual and easy to regress; current labels rely on USB free helpers and `input_free_device()` to tolerate partially initialized state. The handler resubmits on most errors, so persistent transport faults may spam logs.

Study notes: This file is the mouse analogue of `usbkbd.c`; compare their probe/open/IRQ patterns to see the common boot-driver template.
