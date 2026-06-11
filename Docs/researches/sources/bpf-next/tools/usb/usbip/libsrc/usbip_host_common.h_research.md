# Research: sources/bpf-next/tools/usb/usbip/libsrc/usbip_host_common.h

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_host_common.h`
**Purpose:** shared host-backend abstraction for usbip device discovery/export. **Important symbols:** `struct usbip_host_driver_ops`, `struct usbip_host_driver`, `struct usbip_exported_device`, inline wrappers `usbip_driver_open()` etc. **Dependencies/integration:** used by `host_driver`, `device_driver`, and `usbipd`. **Risks/study notes:** flexible-array `uinf[]` means allocation size must match `bNumInterfaces`; callers rely on backend vtable completeness.
