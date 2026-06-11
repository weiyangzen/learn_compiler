# Research: sources/bpf-next/tools/usb/usbip/libsrc/names.h

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/names.h`
**Purpose:** public declarations for the USB name lookup/parser layer. **Important symbols:** `names_vendor`, `names_product`, `names_class`, `names_subclass`, `names_protocol`, `names_init`, `names_free`. **Dependencies/integration:** included by `usbip_common.c` and other library clients. **Risks/study notes:** API is global-state based; callers must manage `names_init()`/`names_free()` sequencing carefully.
