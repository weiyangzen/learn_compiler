# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/Makefile

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/Makefile`
- Purpose: build manifest for OMAP DRM core and DSS components.
- Important symbols/deps: `omapdrm-y` aggregates core DRM files and DSS blocks; conditionally adds fbdev, DPI/VENC/SDI/DSI/HDMI pieces; enables `-DDEBUG` under `CONFIG_OMAP2_DSS_DEBUG`.
- Integration/risk/study notes: good map of subsystem boundaries: generic DRM glue vs DSS hardware blocks.
