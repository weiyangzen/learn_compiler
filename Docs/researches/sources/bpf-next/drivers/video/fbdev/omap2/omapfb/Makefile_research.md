# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/Makefile

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/Makefile`
Purpose: build recipe for OMAP2+ fbdev core and subdirectories.

Important symbols/configuration: conditionally builds `vrfb.o`; always descends into `dss/` and `displays/`; `omap2fb.o` is linked from `omapfb-main.o`, `omapfb-sysfs.o`, and `omapfb-ioctl.o` when `CONFIG_FB_OMAP2` is set.

Dependencies/integration role: shows the omap2 fbdev core is split from display/encoder support.

Risks: none in-code; useful for linkage topology.

Study notes: only the display-side files are visible in this prompt; DSS core and omap2fb main implementation are elsewhere.
