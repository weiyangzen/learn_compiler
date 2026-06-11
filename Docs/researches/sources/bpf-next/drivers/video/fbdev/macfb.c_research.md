# Research: sources/bpf-next/drivers/video/fbdev/macfb.c

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/macfb.c`
Purpose: generic Macintosh fbdev driver for built-in/NuBus framebuffers whose mode setting is mostly fixed and only colormap programming varies. Important symbols: per-chip `*_setpalette()` routines, `macfb_setcolreg()`, `macfb_init()`, global `fb_info`, `macfb_defined`, `macfb_fix`, and model/DAC base constants. Dependencies/integration: uses `mac_bi_data`, Mac model IDs, NuBus enumeration, `ioremap()`, fbdev core registration, and optional boot args `inverse`/`vidtest`; selects palette handler from machine model or NuBus display resource. Risks/study notes: many hard-coded MMIO layouts and magic addresses, heavy reliance on undocumented CLUT semantics, minimal validation of successful `ioremap()` for palette blocks, and mostly fixed timing derived from bootloader data rather than hardware probing.
