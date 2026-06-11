# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt36672a.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt36672a.c`
- Purpose: MIPI-DSI panel driver for NT36672A-based Tianma FHD+ phone panels, structured around a panel descriptor with split “on” command tables and an “off” table.
- Important symbols/config: `struct nt36672a_panel_desc` packages one display mode, physical size, DSI bus settings, and command arrays; `nt36672a_panel_cmd` is a strict 2-byte command/value pair; regulator names and enable-load currents are fixed arrays.
- Dependencies/integration: Uses `regulator_bulk_*`, reset GPIO, DSI low-power multi-context helpers, DRM backlight acquisition from DT, and standard `mipi_dsi_attach/detach`.
- Risks: Command transport only supports 2-byte writes, so this driver cannot express longer payload commands without structural changes; reset timing is explicitly stretched to 200 ms because shorter timing caused intermittent white screens, which signals hardware sensitivity.
- Study notes: Prepare sequence is “power on -> first init block -> exit sleep -> display on -> second init block”; unprepare tolerates command failures by clearing `accum_err` before continuing power-down. Only one `compatible` (`tianma,fhd-video`) is visible here.
