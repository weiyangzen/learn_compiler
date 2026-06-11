# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ams581vf01.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-ams581vf01.c`
- Purpose: Samsung AMS581VF01 AMOLED DSI panel driver with integrated DCS backlight control. `prepare()` enables four rails, pulses reset, sends a short manufacturer init sequence, then exposes a fixed 1080x2340 mode.
- Important symbols/config: `ams581vf01_on()`/`off()` use `mipi_dsi_multi_context` and MCS unlock/lock commands around vendor writes (`MCS_PASSWD`, `MCS_ACCESS_PROT_OFF`); backlight path is `ams581vf01_bl_update_status()` using `mipi_dsi_dcs_set_display_brightness_large()` after temporarily clearing `MIPI_DSI_MODE_LPM`; probe sets 4 lanes, `RGB888`, `VIDEO_BURST`, non-continuous clock, and `prepare_prev_first = true`.
- Dependencies/integration/risks: depends on bulk regulators `vdd3p3`, `vddio`, `vsn`, `vsp`, a mandatory reset GPIO, and `drm_connector_helper_get_modes_fixed()`. Brightness writes mutate `dsi->mode_flags` in place, so concurrent users would need care. The mode is labeled “cmd mode” in the module description but configured as video burst mode, so studying intended host/panel behavior is worthwhile.
