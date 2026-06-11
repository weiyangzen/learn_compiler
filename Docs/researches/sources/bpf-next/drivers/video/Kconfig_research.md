# Research: sources/bpf-next/drivers/video/Kconfig

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/Kconfig`
- Top-level graphics/video Kconfig menu that wires together framebuffer, GPU/DRM, backlight, console, EDID, and helper subsystems under `Graphics support`.
- Important configuration flow: `HAS_IOMEM` gates most graphics stacks; `VIDEO`, `APERTURE_HELPERS`, `SCREEN_INFO`, `VIDEOMODE_HELPERS`, `HDMI`, and `FIRMWARE_EDID` are shared infrastructure symbols; multiple subordinate trees are sourced (`drivers/gpu/*`, `drivers/video/fbdev`, `drivers/video/backlight`, `drivers/video/console`).
- Integration/study notes: this file is structural rather than algorithmic; to understand reachability of any driver here, follow symbol dependencies into sub-Kconfigs and the matching `drivers/video/Makefile`.
