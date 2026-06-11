# Research: sources/bpf-next/arch/arm/mach-omap2/devices.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/devices.c`
- Purpose: minimal legacy platform-device setup, currently only `omap_vout`.
- Important symbols: conditional `omap_vout_resource[]`, `omap_vout_device`, `omap_init_vout()`.
- Dependencies: Kconfig gating for `CONFIG_VIDEO_OMAP2_VOUT` and `CONFIG_FB_OMAP2`; standard platform-device registration.
- Integration role: `display.c` calls `omap_init_vout()` as part of DSS/fb helper device creation.
- Risks/study notes: resource arrays are empty or size-adjusted by framebuffer count config; this is old-style static platform registration, not DT-native.
