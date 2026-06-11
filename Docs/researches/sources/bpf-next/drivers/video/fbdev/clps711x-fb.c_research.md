# Research: sources/bpf-next/drivers/video/fbdev/clps711x-fb.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/clps711x-fb.c`
Purpose: platform fbdev driver for CLPS711X LCD hardware with grayscale/pseudocolor operation up to 4 bpp. Important symbols/config: `struct clps711x_fb_info`, register offsets `CLPS711X_LCDCON/PALLSW/PALMSW/FBADDR`, `clps711x_fb_check_var()`, `clps711x_fb_set_par()`, LCD power hooks via `struct lcd_ops`, and DT properties `display`, `bits-per-pixel`, `ac-prescale`, `cmap-invert`, `syscon`. Dependencies/integration: depends on OF timing parsing, regmap/syscon, clk, regulator, lcd class device, and standard fbdev registration; framebuffer memory and controller MMIO are separate platform resources. Risks: only 1/2/4 bpp are accepted, framebuffer physical address must be 256 MiB aligned, blank callback is a stub, and grayscale palette programming looks compact but subtle because palette words pack multiple nibbles. Study notes: track probe order carefully because DT-derived mode data is converted into `fb_var_screeninfo` before `fb_set_var()`, and LCD enable is explicitly toggled through syscon around `LCDCON` writes.
