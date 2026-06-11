# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/Kconfig

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/Kconfig`
Purpose: Build-time feature switches for the OMAP DSS subsystem.

Important symbols/configuration: `FB_OMAP2_DSS` is the main tristate and selects `VIDEOMODE_HELPERS`, `FB_OMAP2_DSS_INIT`, and `HDMI`. Optional transport/output features are split into `FB_OMAP2_DSS_DPI`, `..._VENC`, `..._SDI`, `..._DSI`, and SoC-specific HDMI symbols. Debug knobs are `FB_OMAP2_DSS_DEBUG`, `..._DEBUGFS`, and `..._COLLECT_IRQ_STATS`. Runtime/performance behavior is influenced by `FB_OMAP2_DSS_MIN_FCK_PER_PCK` and `FB_OMAP2_DSS_SLEEP_AFTER_VENC_RESET`.

Dependencies: `DEBUG_FS` gates debugfs support; `COLLECT_IRQ_STATS` depends on debugfs. HDMI common support is selected by OMAP4/OMAP5-specific options.

Integration role: Controls which source files are built and which runtime branches/limits are compiled in. `CONFIG_FB_OMAP2_DSS_MIN_FCK_PER_PCK` feeds directly into pixel-clock divider search in `dispc.c`; debug options activate logging and debugfs instrumentation in `core.c` and `dispc-compat.c`.

Risks: The clock-ratio knob can make valid timings unsatisfiable if set too aggressively. Feature selection materially changes the platform driver registration array in `core.c`, so disabled transport blocks disappear entirely rather than becoming no-ops.

Study notes: Read this beside `dss/Makefile`; Kconfig names map cleanly onto object lists and conditional code paths.
