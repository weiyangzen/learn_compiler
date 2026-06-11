# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-dsi.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-dsi.c`
- Purpose: MIPI-DSI frontend for ILI9806E panels built on the shared core.
- Important symbols: `struct ili9806e_dsi_panel_desc` describes fixed mode, DSI bus configuration, and optional init callback; `struct ili9806e_dsi_panel` stores DSI handle, descriptor, and orientation; `ili9806e_dsi_prepare()/unprepare()` delegate power to the core and transport init/off locally.
- Configuration/data: two panel descriptors (`com35h3p70ulc_desc`, `dmt028vghmcmi_1d_desc`) with full init sequences and fixed timings; probe fetches orientation from DT and registers the panel through `ili9806e_probe()`.
- Dependencies: MIPI DSI helpers, DRM fixed-mode helper, panel orientation DT helper, shared ILI9806E core.
- Integration role: transport-specific half that converts panel descriptors into DSI lane/format/mode_flags programming and wraps core power management around DCS init/on/off.
- Risks: `ili9806e_dsi_unprepare()` ignores return from `ili9806e_dsi_off()` and returns only power-off status. Remove path calls `mipi_dsi_detach()` without logging failures. Init scripts are long raw page/register sequences.
- Study notes: unlike some other panel drivers, this one uses the shared core for backlight hookup and `prepare_prev_first` policy, so probe logic is thinner than standalone DSI drivers.
