# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-osd-osd101t2587-53ts.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-osd-osd101t2587-53ts.c`
- Purpose: Minimal DSI panel driver for OSD101T2587-53TS, mostly delegating power-state changes to generic DSI peripheral on/off helpers.
- Important symbols/config: `struct osd101t2587_panel` holds one regulator and a pointer to a fixed mode selected from OF match data.
- Dependencies/integration: Uses `mipi_dsi_turn_on_peripheral()` / `mipi_dsi_shutdown_peripheral()`, a single `power` regulator, external backlight from DT, and fixed connector dimensions.
- Risks: No panel-specific command sequence exists here; if hardware ever needs vendor init, this driver is too thin. `enable()` just returns the helper result, so all policy lives in the host/peripheral implementation.
- Study notes: Probe configures 4 lanes, RGB888, video burst + sync pulse + no-EOT. `get_modes()` duplicates the matched mode and sets a hard-coded 217x136 mm size.
