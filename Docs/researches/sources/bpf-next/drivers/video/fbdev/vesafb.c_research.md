# Research: sources/bpf-next/drivers/video/fbdev/vesafb.c

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/vesafb.c`
- Purpose: Generic VESA framebuffer that uses boot-time `screen_info` and does not re-enter the BIOS for mode setting after boot.
- Important symbols/configuration: `vesafb_probe()` derives geometry/depth/PMI info from `struct screen_info`; `vesafb_setup()` parses `inverse`, `redraw/ypan/ywrap`, `vgapal/pmipal`, `mtrr`, `vtotal`, `vremap`; `vesa_setpalette()` and `vesafb_pan_display()` optionally use VGA registers or PMI on i386; `vesafb_destroy()` owns teardown.
- Dependencies: `sysfb` platform data, aperture management, `screen_info`/`video.S` boot setup, VGA ports, optional protected mode interface pointers from BIOS.
- Integration role: Low-complexity fallback fbdev driver for systems already placed into a VESA linear framebuffer mode by firmware/boot code.
- Risks: It trusts boot firmware’s `screen_info` heavily; mode switching is absent; request failures for video memory/VGA IO are tolerated and may mask resource conflicts; 8bpp palette mutability depends on VGA compatibility or PMI availability.
- Study notes: The probe path is the whole design: parse boot info, size/map memory, optionally configure PMI/panning, register fb. Compare with `uvesafb.c` to see what functionality is missing by design.
