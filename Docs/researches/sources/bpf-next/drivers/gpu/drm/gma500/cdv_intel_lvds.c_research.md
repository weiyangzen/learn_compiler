# Research: sources/bpf-next/drivers/gpu/drm/gma500/cdv_intel_lvds.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/cdv_intel_lvds.c`
Purpose: Cedarview LVDS panel path, including panel power/backlight control, fixed-mode handling, scaling/pfit programming, EDID/VBT discovery, and connector properties. Important symbols: `cdv_intel_lvds_get_max_backlight`, `cdv_intel_lvds_set_backlight`, `cdv_intel_lvds_set_power`, mode fixup to panel timings, `cdv_intel_lvds_get_modes`, `lvds_is_present_in_vbt`, and `cdv_intel_lvds_init()`. Dependencies/integration: relies on `dev_priv` VBT state (`panel_fixed_mode`, `lvds_enabled_in_vbt`, `lfp_lvds_vbt_mode`), GMBUS/I2C helpers, and generic GMA encoder lifecycle. Risks/study notes: many old-style synchronous polling loops on panel power registers, init path has several fallback heuristics for panel detection, and a comment notes missing cleanup for `i2c_bus`.
