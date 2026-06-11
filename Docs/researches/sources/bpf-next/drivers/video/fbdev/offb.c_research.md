# Research: sources/bpf-next/drivers/video/fbdev/offb.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/offb.c`
- Purpose: generic Open Firmware framebuffer wrapper for already-initialized display hardware. It does not modeset the GPU; it maps firmware-provided framebuffer memory and optionally applies palette “hacks” for several chip families.
- Important symbols: `struct offb_par`; palette types enum `cmap_*`; fb ops `offb_setcolreg`, `offb_blank`, `offb_set_par`, `offb_destroy`; resource/map helpers `offb_map_reg()`, `offb_init_palette_hacks()`, `offb_init_fb()`, `offb_init_nodriver()`; two platform drivers `bootx-noscreen` and `of-display`.
- Dependencies: OF properties (`width`, `height`, `depth`, `linebytes`, `address`, `linux,bootx-*`), aperture management, platform device plumbing, optional PPC32/BootX pieces, assorted MMIO palette programming paths for ATI/IBM/QEMU devices.
- Integration role: fallback/simple display bring-up based on firmware state, especially on PowerPC/Open Firmware systems. It translates OF node properties into a registered fbdev and keeps enough palette control to blank/unblank or support 8bpp updates.
- Risks: address discovery is explicitly heuristic and platform-specific; supported depths are limited to 8/15/16/32; palette handling varies by chipset and may be unavailable (`cmap_unknown` -> static pseudocolor); offb assumes firmware left hardware usable.
- Study notes: the most important conceptual split is “map and expose existing framebuffer” versus “real GPU driver”; `offb_init_palette_hacks()` shows how much device-specific knowledge is needed even for a supposedly generic OF framebuffer.
