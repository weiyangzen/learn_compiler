# Research: sources/bpf-next/tools/usb/usbip/src/usbip_unbind.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/usbip_unbind.c`
**Purpose:** unbinds a device from `usbip-host` and triggers reprobe. **Important symbols:** `unbind_device()`, sysfs `unbind` and `rebind` attribute writes, `modify_match_busid(busid, 0)`. **Dependencies/integration:** uses libudev for existence/driver checks and sysfs helpers for control. **Risks/study notes:** the `snprintf()` for `rebind_attr_path` uses `sizeof(unbind_attr_path)` instead of its own array, harmless here because sizes match but easy to regress.
