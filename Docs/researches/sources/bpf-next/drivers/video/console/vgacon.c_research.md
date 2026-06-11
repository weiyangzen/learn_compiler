# Research: sources/bpf-next/drivers/video/console/vgacon.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/console/vgacon.c`
Purpose: classic VGA/EGA/CGA/MDA text console backend, handling startup detection, cursor control, palette programming, blanking, hard scrollback/origin tricks, font upload, and console resize. It is the default low-level console when a VGA-like boot screen is registered.

Important symbols/config: the many `vga_*` globals describing hardware state, `vgacon_startup()`, `vgacon_init()`, `vgacon_cursor()`, `vgacon_scroll()`, `vgacon_do_font_op()`, `vgacon_adjust_height()`, and exported `vga_con`. `vgacon_register_screen()` sets `conswitchp` and seeds the boot `screen_info` source.

Dependencies/integration role: depends on raw VGA I/O, `screen_info`, VT/unimap helpers, and the generic console core. It can fall back to `dummy_con` when no usable VGA text environment exists, and it exports operations used by other kernel subsystems.

Risks/study notes: this is dense stateful low-level code with many global flags (`vga_is_gfx`, `vga_vesa_blanked`, `vga_512_chars`, hardscroll state). Font loading directly reprograms sequencer/graphics controller registers and may change console geometry. Scroll/origin handling only works in text mode and interacts subtly with wraparound VRAM use.
