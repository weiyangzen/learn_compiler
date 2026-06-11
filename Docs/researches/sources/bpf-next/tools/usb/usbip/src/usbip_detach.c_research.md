# Research: sources/bpf-next/tools/usb/usbip/src/usbip_detach.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/usbip_detach.c`
**Purpose:** detaches an imported USB/IP device from a local vhci port. **Important symbols:** `detach_port()`, CLI parsing for `-p/--port`. **Dependencies/integration:** opens vhci state via `usbip_vhci_driver_open()`, removes state files in `VHCI_STATE_PATH`, then writes the vhci `detach` sysfs attribute. **Risks/study notes:** it removes the per-port file and then `rmdir`s the state directory unconditionally, which is simplistic if multiple ports are active.
