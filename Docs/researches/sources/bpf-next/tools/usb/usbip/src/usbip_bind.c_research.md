# Research: sources/bpf-next/tools/usb/usbip/src/usbip_bind.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/usbip_bind.c`
**Purpose:** binds a local physical USB device to the `usbip-host` kernel driver. **Important symbols:** `bind_usbip()`, `unbind_other()`, `bind_device()`, use of `modify_match_busid()`. **Dependencies/integration:** talks to sysfs driver bind/unbind files and libudev for device lookup/driver checks. **Risks/study notes:** unbind/bind sequence is operationally sensitive; some libudev object lifetimes are not cleaned up carefully; the code explicitly rejects hub devices and vhci-backed devices to avoid nonsense/bind loops.
