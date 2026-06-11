# Research: sources/bpf-next/tools/usb/usbip/libsrc/usbip_device_driver.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_device_driver.c`
**Purpose:** usbip backend for virtual UDC/device mode, exposing gadgets bound to `usbip-vudc`. **Important symbols:** `read_usb_vudc_device()`, `is_my_device()` via `USB_UDC_NAME`, `device_driver` vtable. **Dependencies/integration:** plugs into the generic host-driver abstraction but enumerates `udc` subsystem devices and reads `dev_desc` plus `current_speed`. **Risks/study notes:** interface enumeration is intentionally absent for vUDC; descriptor file reads assume the sysfs-provided blob layout matches `struct usb_device_descriptor`.
