# Research: sources/bpf-next/drivers/video/fbdev/pmag-ba-fb.c

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/pmag-ba-fb.c`
- Purpose: TurboChannel PMAG-BA 8bpp color framebuffer driver with BT459 palette programming.
- Important symbols/configuration: fixed mode `pmagbafb_defined`, fixed layout `pmagbafb_fix`, private state `struct pmagbafb_par`, DAC helpers `dac_write/dac_read`, palette path `pmagbafb_setcolreg()`.
- Dependencies: TurboChannel bus, `video/pmag-ba-fb.h`, MMIO byte accessors, fbdev cmap allocation.
- Integration role: fixed-resolution pseudocolor framebuffer with minimal control surface, suitable for console/legacy userspace.
- Risks: no blanking, panning, or general cursor API; hardware cursor is only disabled once at probe with `pmagbafb_erase_cursor()`; correctness depends on the fixed memory map and BT459 sequencing barriers.
- Study notes: probe allocates a full 256-entry cmap, maps MMIO and framebuffer separately, and uses `get_device()`/`put_device()` around registration lifetime.
