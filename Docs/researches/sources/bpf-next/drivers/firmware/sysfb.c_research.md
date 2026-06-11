# Research: sources/bpf-next/drivers/firmware/sysfb.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/sysfb.c`
- Purpose: generic firmware-framebuffer handoff layer that inspects global `screen_info` and registers either a `simple-framebuffer` device or a legacy framebuffer platform device.
- Important symbols: global `pd`, `disabled`, and `disable_lock` coordinate one-time registration; `sysfb_disable()` can block future registration and unregister an existing device; `sysfb_handles_screen_info()` advertises whether `screen_info` is usable at all.
- Dependencies/integration: pulls parent PCI device from `screen_info_pci_dev()`, checks the PCI memory-enable bit, applies screen-info fixups and EFI quirks, then tries `sysfb_parse_mode()`/`sysfb_create_simplefb()` before falling back to `ega/vga/vesa/efi/platform-framebuffer`.
- Risks/study notes: only one global framebuffer device is managed here; legacy fallback is intentionally used when `simplefb` mode parsing fails, so mode compatibility logic in `sysfb_simplefb.c` is the key acceptance gate.
