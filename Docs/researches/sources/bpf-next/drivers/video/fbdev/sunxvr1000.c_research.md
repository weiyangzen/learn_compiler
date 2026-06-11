# Research: sources/bpf-next/drivers/video/fbdev/sunxvr1000.c

Source group: `group-003503-f5a93eada53f`
Grouped report: `Docs/researches/groups/group-003503-f5a93eada53f_research.md`

## `sources/bpf-next/drivers/video/fbdev/sunxvr1000.c`
- Purpose: minimal OF/platform framebuffer binding for Sun XVR-1000 on sparc64, assuming firmware already configured the device.
- Important symbols/config: `struct gfb_info` stores OF node, framebuffer base, dimensions, and pseudo-palette; `gfb_get_props()` reads `width`, `height`, `depth`; `gfb_set_fbinfo()` hardwires visual layout and allocates a 256-entry cmap.
- Dependencies: relies on Open Firmware properties and `platform_device` resources, especially `op->resource[6]` for framebuffer memory; uses generic `FB_DEFAULT_IOMEM_OPS`.
- Integration role: `gfb_probe()` maps the BAR/resource, fills `fb_info`, and registers a dumb memory-backed framebuffer named `gfb`.
- Risks: no mode-setting, blanking, accel, or remove path is implemented here; `line_length` is hardcoded to `16384`, so correctness depends on firmware/resource conventions matching that assumption.
- Study notes: color packing in `gfb_setcolreg()` is `0x00BBGGRR`, and `fix.visual` flips between `TRUECOLOR` and `PSEUDOCOLOR` only from OF `depth`; this is essentially a firmware handoff driver.
