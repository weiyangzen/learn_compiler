# Research: sources/bpf-next/drivers/firmware/efi/earlycon.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/earlycon.c`
- Purpose: framebuffer-backed EFI early console (`earlycon=efifb`) for very early text output.
- Important symbols: `efi_earlycon_setup()`, `efi_earlycon_write()`, `efi_earlycon_remap_fb()`, `efi_earlycon_scroll_up()`, `efi_earlycon_reprobe()`.
- Dependencies: `sysfb_primary_display`, early mapping APIs, font subsystem, console registration state.
- Integration role: boot diagnostics before full console drivers, with optional persistence under `keep_bootcon`.
- Risks: assumes 32bpp framebuffer and does direct pixel writes. Scroll logic tracks prior line widths in a fixed `efi_x_array[1024]`; large numbers of text rows or unusual resolutions are worth checking against `max_line_y`.
