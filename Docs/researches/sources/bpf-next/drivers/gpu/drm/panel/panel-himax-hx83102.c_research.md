# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83102.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83102.c`
- Purpose: DRM MIPI-DSI panel driver for multiple HX83102-based panels, with one shared power/prepare pipeline and per-panel init command tables.
- Important symbols: `struct hx83102` holds regulators/GPIO/orientation/descriptor; `struct hx83102_panel_desc` binds mode, physical size, optional backlight support, and panel-specific `init`; `hx83102_prepare()` sequences `pp1800 -> avdd/avee -> GPIO reset pulse train -> desc->init() -> sleep out/display on`.
- Configuration/data: large per-panel init functions (`starry_*`, `boe_*`, `csot_*`, `ivo_*`, `kingdisplay_*`, `holitech_*`) encode vendor command tables and timing quirks (`msleep(50/60/110)`, bank switching, undocumented registers). `hx83102_of_match[]` maps DT compatibles to descriptors and modes.
- Dependencies: Linux regulator/GPIO/backlight APIs, DRM panel core, MIPI DSI helpers including `mipi_dsi_multi_context`, optional DT backlight/orientation lookup.
- Integration role: generic panel driver reused across several 1200x1920 WUXGA-class panels plus one 720x1600 panel; exposes optional DCS backlight fallback when no external backlight is declared.
- Risks: command tables are opaque and highly panel-specific; changing shared sequencing can break any compatible. Many registers are unnamed (`UNKNOWN_*`), so bring-up/debug depends on downstream/vendor knowledge. Error unwinding is careful but only around power-up path.
- Study notes: common pattern is “shared transport/power + descriptor-driven init blob”. `prepare_prev_first = true` matters for bridge ordering. Backlight writes temporarily clear `MIPI_DSI_MODE_LPM`, unlike most init traffic.
