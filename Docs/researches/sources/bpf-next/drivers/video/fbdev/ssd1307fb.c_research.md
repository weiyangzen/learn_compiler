# Research: sources/bpf-next/drivers/video/fbdev/ssd1307fb.c

Source group: `group-003502-0472b9b15f9a`
Grouped report: `Docs/researches/groups/group-003502-0472b9b15f9a_research.md`

## `sources/bpf-next/drivers/video/fbdev/ssd1307fb.c`
- Purpose: I2C fbdev driver for Solomon SSD1305/1306/1307/1309 monochrome OLED controllers, with deferred framebuffer flush, optional PWM/regulator/reset control, backlight/contrast integration, and per-compatible initialization defaults.
- Important symbols/configuration: `struct ssd1307fb_par` stores geometry, offsets, init parameters, cached address ranges, and device resources; `struct ssd1307fb_deviceinfo` supplies chip-family defaults (`vcomh`, clocking, PWM/chargepump requirements); `ssd1307fb_update_rect()` converts linear 1bpp fb memory into controller page/column byte order; `ssd1307fb_init()` performs the controller init sequence.
- Dependencies: fbdev deferred sysmem ops, I2C, firmware properties (`device_property_read_*`), PWM, GPIO reset, regulator, and backlight core. Device matching is via OF compatible strings and legacy I2C IDs.
- Integration role: probe allocates `fb_info`, resolves chip variant from OF match data, reads geometry/timing/polarity properties, allocates 1bpp framebuffer storage, installs deferred I/O, powers/resets the panel, runs the init sequence, registers a backlight device for contrast, and finally registers the framebuffer.
- Risks: transfer format is page-oriented and `ssd1307fb_update_rect()` repacks individual bits, so correctness depends on line length/bit ordering matching controller expectations. `remove()` unconditionally disables PWM and calls `pwm_put()`, which assumes the optional PWM path is either valid or safely no-op. Refresh cadence is module-param controlled (`refreshrate`), so too-low values can increase I2C traffic substantially.
- Study notes: the driver caches current column/page address windows and skips reprogramming them when unchanged, which matters because full-screen refreshes are frequent under deferred I/O. `fb_fix_screeninfo.visual` is `FB_VISUAL_MONO10`, matching the controller’s one-bit semantics rather than RGB formats.
