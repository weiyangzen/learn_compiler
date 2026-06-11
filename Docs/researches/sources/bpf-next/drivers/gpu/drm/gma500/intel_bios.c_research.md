# Research: sources/bpf-next/drivers/gpu/drm/gma500/intel_bios.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/intel_bios.c`
Purpose: parses Intel VBT/BDB BIOS data for panel, SDVO, LVDS backlight, eDP, and child-device configuration. Important symbols: `find_section`, `parse_edp`, `fill_detail_timing_data`, `parse_backlight_data`, `parse_lfp_panel_data`, `parse_sdvo_panel_data`, `parse_general_features`, `parse_sdvo_device_mapping`, `parse_driver_features`, `parse_device_mapping`, `psb_intel_init_bios`, and `psb_intel_destroy_bios`. Dependencies/integration: fills many `drm_psb_private` fields later consumed by LVDS/eDP/output init and backlight logic. Risks/study notes: parser trusts packed BIOS layout heavily, supports both OpRegion and ROM scanning, and allocates duplicated mode/device data that must be explicitly freed by destroy.
