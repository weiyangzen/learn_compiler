# Research: sources/bpf-next/tools/usb/usbip/src/utils.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/utils.c`
**Purpose:** helper for updating the `usbip-host` driver’s `match_busid` filter. **Important symbols:** `modify_match_busid(busid, add)`. **Dependencies/integration:** used by bind/unbind flows before touching sysfs bind state. **Risks/study notes:** command buffer is small but sized to `SYSFS_BUS_ID_SIZE + 4`, matching `add ` / `del ` prefixes only.
