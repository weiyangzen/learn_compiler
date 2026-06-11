# Research: sources/bpf-next/tools/usb/usbip/libsrc/names.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/names.c`
**Purpose:** parses a `usb.ids`-style database into hash tables for vendor/product/class naming. **Important symbols:** per-type structs (`vendor`, `product`, `class`, `subclass`, `protocol`), fixed-size hash tables, `names_*()` lookup functions, pool allocator `my_malloc()`, parser `parse()`. **Dependencies/integration:** consumed through `usbip_common.c` for pretty-printing devices and interfaces. **Risks/study notes:** `names_free()` frees pooled memory but does not reset global hash-table heads or `pool_head`, so re-init/use-after-free scenarios are unsafe; parser is format-specific and line-buffer-limited.
