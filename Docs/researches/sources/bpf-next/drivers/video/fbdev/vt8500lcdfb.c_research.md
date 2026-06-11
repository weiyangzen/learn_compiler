# Research: sources/bpf-next/drivers/video/fbdev/vt8500lcdfb.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/vt8500lcdfb.c`
Purpose: separate platform framebuffer driver for VIA/WonderMedia VT8500 LCD hardware, unrelated to the UniChrome PCI stack except directory placement. Important symbols: `vt8500lcd_set_par()` programs controller timing registers and pixel format, `vt8500lcd_setcolreg()`, `vt8500lcd_ioctl(FBIO_WAITFORVSYNC)`, `vt8500lcd_pan_display()`, IRQ handler, `vt8500lcd_probe/remove()`, and OF match table `"via,vt8500-fb"`. Dependencies/integration: depends on DT timing data (`of_get_fb_videomode`, `of_get_display_timings`), DMA-coherent framebuffer/palette allocation, and optional graphics engine helpers from `wmt_ge_rops.h`. Risks/study notes: driver allocates double-height virtual framebuffer for panning, assumes DMA memory is available, and only palette-blanking truly blanks pseudocolor modes.
