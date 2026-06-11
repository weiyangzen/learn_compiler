# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-edp.c

Source group: `group-001759-6a06f5016eec`
Grouped report: `Docs/researches/groups/group-001759-6a06f5016eec_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-edp.c`
- Purpose: generic/simple eDP panel driver supporting fixed-mode panels, timing-ranged panels, and generic `edp-panel` devices identified at runtime from EDID with panel-specific delay tables.
- Important symbols/config: `struct panel_delay` models all power-sequencing delays; `struct panel_desc` holds fixed modes or `display_timing` ranges plus size/bpc; `struct edp_panel_entry` maps EDID identities to known delay recipes and optional mode overrides; `struct panel_edp` tracks runtime PM timestamps, DDC/AUX access, HPD handling, regulators/GPIOs, cached EDID, and orientation.
- Dependencies/integration: integrates with DRM panel, runtime PM, DP AUX/EDID/DDC, DP AUX backlight, debugfs (`detected_panel`), and both platform and `dp_aux_ep` buses. `panel_edp_probe()` is the shared core; `generic_edp_panel_probe()` powers the panel long enough to read EDID and select a delay profile from `edp_panels`.
- Risks: timing semantics are subtle and split across `prepare`, HPD wait, `enable`, and `unprepare`; if EDID or identification fails, the driver falls back to intentionally conservative delays but may still rely on external mode information; shutdown contains compatibility workarounds because not all DRM drivers guarantee atomic shutdown sequencing.
- Study notes: the file’s architecture matters more than any single panel entry. Read `panel_edp_prepare_once()`, `panel_edp_enable()`, `panel_edp_get_modes()`, `panel_edp_parse_panel_timing_node()`, and `find_edp_panel()` to understand power sequencing, EDID-vs-hardcoded mode selection, DT override validation, and the role of the large delay database.
