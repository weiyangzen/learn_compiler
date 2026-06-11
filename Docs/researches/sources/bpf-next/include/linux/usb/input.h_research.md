# Research: sources/bpf-next/include/linux/usb/input.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/input.h`
- Purpose: tiny bridge helper from `struct usb_device` descriptors to Linux input subsystem IDs.
- Important symbols: `usb_to_input_id()` copies vendor/product/bcdDevice into `struct input_id` with `BUS_USB`.
- Dependencies/integration: depends on `<linux/usb.h>`, `<linux/input.h>`, and endian helpers; intended for USB input drivers when registering input devices.
- Risks/study notes: no validation or quirks handling; it assumes the USB device descriptor is already available and uses raw descriptor fields only.
