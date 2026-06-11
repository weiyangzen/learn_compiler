# Research: sources/bpf-next/drivers/video/fbdev/ep93xx-fb.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/ep93xx-fb.c`
Framebuffer driver for EP93xx SoCs, covering register programming, timing setup, clock programming, palette/LUT updates, DMA-backed video RAM allocation, mmap, and platform callback integration through `ep93xxfb_mach_info`. Important symbols are `struct ep93xx_fbi`, `ep93xxfb_set_pixelmode()`, `ep93xxfb_set_timing()`, `ep93xxfb_set_par()`, `ep93xxfb_setcolreg()`, `ep93xxfb_alloc_videomem()`, and the platform probe/remove path. Visible risks are substantial: `ep93xxfb_check_var()` mutates `info` via `ep93xxfb_set_pixelmode()` instead of validating the passed `var`, video memory is allocated with `dma_alloc_wc()` but freed with `dma_free_coherent()`, and cleanup uses `kfree(info)` even though allocation came from `framebuffer_alloc()`.
