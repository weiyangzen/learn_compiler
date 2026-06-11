# Research: sources/bpf-next/drivers/gpu/drm/sun4i/Makefile

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/Makefile`
- Purpose: object composition for the Allwinner DRM subsystem.
- Important symbols/config: grouped composite objects such as `sun4i-drm-y`, `sun4i-drm-hdmi-y`, `sun8i-mixer-y`, `sun4i-tcon-y`; conditional linkage based on Kconfig.
- Dependencies: Kconfig symbols from `sun4i/Kconfig`.
- Integration role: reveals subsystem layering: core DRM (`sun4i_drv.o`, `sun4i_framebuffer.o`), TCON driver bundle, optional backend/frontend, HDMI helpers, DE2 mixer, DSI, and TCON TOP.
- Risks: `sun4i-frontend.o` is only built when `CONFIG_DRM_SUN4I_BACKEND` is enabled, matching runtime assumptions in `sun4i_drv.c`; disabling backend removes frontend support entirely.
- Study notes: `sun4i-tv.o`, `sun6i_drc.o`, and other referenced objects are outside this prompt, so this file is the main visible map of missing adjacent components.
