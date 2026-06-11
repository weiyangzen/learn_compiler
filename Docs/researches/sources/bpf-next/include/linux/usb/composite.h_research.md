# Research: sources/bpf-next/include/linux/usb/composite.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/composite.h`
Purpose: the USB gadget composite framework interface for building multi-function and/or multi-configuration devices. Important symbols are `USB_GADGET_DELAYED_STATUS`, descriptor buffer sizes, `struct usb_os_desc*`, `struct usb_function`, `struct usb_configuration`, `struct usb_composite_driver`, `struct usb_composite_dev`, plus registration/helpers like `usb_add_function`, `usb_add_config`, `usb_interface_id`, `usb_composite_probe`, and configfs-backed function registration APIs. Dependencies are extensive across gadget core, configfs, WebUSB, OS descriptors, and string-ID management; integration role is the central composition layer above UDC drivers and below individual gadget functions. Risks/study notes: control-request completion can be deliberately delayed and reference-counted, descriptor tables are speed-specific, and correct lifetime pairing of bind/unbind/free callbacks is essential.
