# Research: sources/bpf-next/tools/usb/usbip/libsrc/Makefile.am

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/Makefile.am`
**Purpose:** builds shared library `libusbip.la`. **Important symbols/configuration:** injects `USBIDS_FILE` CPP macro from `@USBIDS_DIR@`, uses `@EXTRA_CFLAGS@`, sets libtool `-version-info`, lists all library sources. **Dependencies/integration:** library is the common implementation used by `usbip` and `usbipd`. **Risks/study notes:** build-time `USBIDS_FILE` wiring is important because many user-facing listings depend on it.
