# Research: sources/bpf-next/tools/usb/usbip/src/Makefile.am

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/Makefile.am`
**Purpose:** builds the `usbip` and `usbipd` binaries against `libusbip`. **Important symbols/configuration:** includes `libsrc`, injects `USBIDS_FILE`, links `libusbip.la`, lists CLI and daemon source sets. **Dependencies/integration:** the executable layer depends entirely on the shared library plus small command modules. **Risks/study notes:** `usbip_network.c` is shared by client and daemon, so protocol changes affect both.
