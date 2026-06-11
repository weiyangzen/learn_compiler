# Research: sources/bpf-next/drivers/video/fbdev/pm2fb.c

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/pm2fb.c`
- Purpose: full PCI fbdev driver for Permedia2/Permedia2V/TVP4020 boards with mode setting, acceleration, cursor support, and palette programming.
- Important symbols/configuration: module/boot params `mode_option`, `lowhsync`, `lowvsync`, `noaccel`, `nomtrr`, `hwcursor`; private state `struct pm2fb_par`; hardware helpers `pm2_RD/WR`, RDAC accessors, FIFO waiting; mode paths `pm2fb_check_var()` and `pm2fb_set_par()`; accel ops `pm2fb_fillrect/copyarea/imageblit`; cursor ops `pm2fb_cursor()`.
- Dependencies: PCI, `video/permedia2.h`, fb modedb, write-combining APIs, optional CVision-specific memory defaults from `cvisionppc.h`.
- Integration role: this is a self-contained accelerated framebuffer stack for several closely related chips, including register reset, PLL programming, and aperture endian handling.
- Risks: `pm2fb_fix` is global mutable state, which matches the comment that multi-board support is not really handled; many command paths spin in FIFO wait loops; 24bpp has special-case aperture/render logic and is the most fragile path; no explicit serialization protects acceleration and cursor MMIO writes.
- Study notes: probe stashes `MEM_CONTROL`, `BOOT_ADDRESS`, and `MEM_CONFIG` so reset can restore a sane board state; endianness handling is split between aperture byte swapping and 24bpp color-order changes.
