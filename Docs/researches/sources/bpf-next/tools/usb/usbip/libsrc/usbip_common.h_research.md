# Research: sources/bpf-next/tools/usb/usbip/libsrc/usbip_common.h

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_common.h`
**Purpose:** central shared header for usbip userspace structs, constants, logging macros, and common helpers. **Important symbols/configuration:** path constants, driver names, protocol status codes, `struct usbip_usb_device`, `struct usbip_usb_interface`, `err/info/dbg` macros, `USBIDS_FILE`/`VHCI_STATE_PATH` defaults. **Dependencies/integration:** included nearly everywhere in usbip code. **Risks/study notes:** logging macros depend on global mutable flags; ABI-relevant packed structs must stay aligned with protocol/kernel expectations.
