# Research: sources/bpf-next/drivers/usb/host/xhci-ext-caps.h

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-ext-caps.h`
- Purpose: centralizes extended-capability IDs, register field macros, a few controller command/status constants, and the inline capability walker.
- Important symbols/config: `XHCI_EXT_CAPS_*`, `XHCI_HCC_EXT_CAPS()`, PSI parsing macros (`XHCI_EXT_PORT_*`), Intel SPR shadow constants, and `xhci_find_next_ext_cap()`.
- Dependencies: `linux/io.h` for `readl()`, and all xHCI users that need capability scanning or protocol PSI parsing.
- Integration role: shared low-level definition header used by memory setup, hub code, debugfs, and vendor-cap handlers.
- Risks/study notes: `xhci_find_next_ext_cap()` skips the `start` capability itself and returns byte offsets derived from dword pointers; callers must handle `0` as both “not found” and invalid MMIO read termination.
