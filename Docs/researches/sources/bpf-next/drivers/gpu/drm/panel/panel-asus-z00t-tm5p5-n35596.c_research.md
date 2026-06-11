# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-asus-z00t-tm5p5-n35596.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-asus-z00t-tm5p5-n35596.c`
- Purpose: MIPI DSI video-mode panel driver for the ASUS Z00T TM5P5/NT35596 1080x1920 display, with DCS backlight control.
- Important symbols: `tm5p5_nt35596_on()` sends a long vendor command sequence via `mipi_dsi_multi_context`; `tm5p5_nt35596_bl_ops` implements brightness get/set using DCS brightness commands; `tm5p5_nt35596_mode` encodes timing.
- Dependencies: two regulators (`vdd`, `vddio`), reset GPIO, DRM panel core, MIPI DSI helpers, backlight class.
- Integration role: exposes a DSI panel with integrated backlight object and fixed preferred mode; sets DSI flags for burst video, HSE, no EOT, non-continuous clock, and low-power commands.
- Risks: no explicit `.disable`; teardown is folded into `unprepare`. Brightness ops toggle `MIPI_DSI_MODE_LPM` in-place on the shared `dsi->mode_flags`, so concurrent command expectations matter.
- Study notes: the panel’s bring-up/reset timings are tightly encoded; compare to other DSI drivers here to see common `prepare/unprepare` patterns.
