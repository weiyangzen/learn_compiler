# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-innolux-ej030na.c

Source group: `group-001761-f0bfc4c48481`
Grouped report: `Docs/researches/groups/group-001761-f0bfc4c48481_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-innolux-ej030na.c`
- Purpose: SPI/regmap-driven DRM panel driver for the Innolux/Chimei EJ030NA TFT LCD, unlike the surrounding DSI drivers.
- Important symbols: `struct ej030na_info` describes modes, physical size, bus format, and bus flags; `struct ej030na` stores the SPI device, regmap, regulator, reset GPIO, and matched panel info. `ej030na_init_sequence[]` is the fixed register program sent after reset.
- Configuration/data: exposes two timing modes (60 Hz and 50 Hz) via `ej030na_modes[]`; `ej030na_info` sets `MEDIA_BUS_FMT_RGB888_3X8_DELTA` and `DRM_BUS_FLAG_PIXDATA_SAMPLE_POSEDGE | DRM_BUS_FLAG_DE_LOW`. The driver uses `DRM_MODE_CONNECTOR_DPI`.
- Dependencies/integration: depends on SPI + regmap, a single `"power"` regulator, `"reset"` GPIO, and optional OF backlight. `prepare()` powers the panel, toggles reset, then issues `regmap_multi_reg_write()`. `enable()/disable()` only toggle standby via register `0x2b`.
- Risks/study notes: error handling is minimal after enable/disable; `regmap_write()` return values are ignored in `enable()` and `disable()`. The 60 Hz mode’s `vsync_end` equals `vtotal`, which looks unusual and worth double-checking if timing issues appear. This is a good contrast case versus the DSI drivers: panel protocol is regmap/SPI plus explicit media-bus metadata rather than DCS/DSI.
