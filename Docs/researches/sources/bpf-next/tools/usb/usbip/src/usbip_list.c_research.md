# Research: sources/bpf-next/tools/usb/usbip/src/usbip_list.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/usbip_list.c`
**Purpose:** implements `usbip list` for remote exportable devices, local physical devices, and local vUDC gadgets. **Important symbols:** `get_exported_devices()`, `list_exported_devices()`, `list_devices()`, `list_gadget_devices()`, parsable/non-parsable printers. **Dependencies/integration:** uses network PDUs, libudev enumeration, and USB IDs naming. **Risks/study notes:** gadget listing has an obvious bug where `idProduct_buf` is filled from `idVendor`; gadget name lookup double-applies endianness on host-order values; local listing is stricter than `read_attr_value()` and may reject unconfigured devices.
