# Research: sources/bpf-next/include/linux/usb.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb.h`
Purpose: the central kernel USB host-side API, defining descriptor wrappers, device/interface/bus/driver/URB data structures, matching macros, power-management helpers, and transfer submission interfaces. Important symbols are too numerous to list exhaustively, but major clusters are descriptor wrappers (`usb_host_endpoint/interface/config/bos`), runtime objects (`usb_interface`, `usb_device`, `usb_bus`), driver types (`usb_driver`, `usb_device_driver`, `usb_class_driver`), transfer machinery (`struct urb`, anchors, fill helpers, pipe encoding macros, synchronous messaging APIs), and device-ID match macros (`USB_DEVICE`, `USB_INTERFACE_INFO`, etc.). Dependencies span nearly every core kernel subsystem involved in I/O, PM, DMA, sysfs, and driver binding; this header is the primary integration contract for USB host controller code and client drivers. Risks/study notes: many fields are documented as core-owned vs driver-owned, PM helpers are config-gated, pipe encoding is legacy but pervasive, and subtle endpoint/altsetting/power-state rules mean most consumers should follow helper APIs rather than manipulate fields directly.
