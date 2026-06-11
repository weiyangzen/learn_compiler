# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-lvds.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lvds.c`
- Purpose: Generic LVDS panel driver driven almost entirely by DT timing and bus-format properties.
- Important symbols: `panel_lvds_parse_dt()` pulls orientation, a single `drm_display_mode`, bus flags, panel label, and LVDS `data-mapping`; `panel_lvds_get_modes()` copies those values into the connector and advertises orientation.
- Configuration/integration: platform-driver model, optional `"power"` regulator plus optional `"enable"` and `"reset"` GPIOs, external backlight via `drm_panel_of_backlight()`, LVDS connector type.
- Runtime flow: prepare only enables the regulator and enable GPIO; unprepare reverses that. There is no controller programming because the driver assumes a “dumb” LVDS panel described by DT timing.
- Risks: `reset_gpio` is acquired but never used; the file explicitly warns that complex power sequencing or multiple supplies should use a dedicated driver instead of this generic one.
- Study notes: this is the baseline “data-only panel” implementation in the group; most other files add controller-specific command transport on top of the same DRM panel lifecycle.
