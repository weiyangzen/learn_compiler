# Research: sources/bpf-next/arch/arm/mach-omap2/fb.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/fb.c`
- Purpose: legacy VRFB and framebuffer platform-device registration.
- Important symbols: `omap2_vrfb_resources[]`, `omap3_vrfb_resources[]`, `omap_init_vrfb()`, static `omap_fb_device`, `omap_init_fb()`.
- Dependencies: CPU family helpers, `platform_device_register_resndata()`, `linux/omapfb.h`.
- Integration role: used by `display.c` to instantiate helper devices when DSS is enabled.
- Risks/study notes: hard-coded VRFB physical windows are SoC-specific; non-OMAP2/3 families silently no-op for VRFB.
