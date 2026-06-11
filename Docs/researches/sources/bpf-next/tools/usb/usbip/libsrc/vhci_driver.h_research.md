# Research: sources/bpf-next/tools/usb/usbip/libsrc/vhci_driver.h

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/vhci_driver.h`
**Purpose:** declarations and structs for client-side vhci management. **Important symbols:** `enum hub_speed`, `struct usbip_imported_device`, `struct usbip_vhci_driver`, open/refresh/attach/detach APIs. **Dependencies/integration:** used by `usbip attach`, `detach`, and `port`. **Risks/study notes:** packed state here must stay consistent with what `vhci_driver.c` populates from sysfs.
