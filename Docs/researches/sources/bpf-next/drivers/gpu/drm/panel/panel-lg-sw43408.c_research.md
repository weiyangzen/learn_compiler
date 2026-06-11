# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-lg-sw43408.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lg-sw43408.c`
- Purpose: High-end LG SW43408 DSI panel driver for a 1080x2160 panel that only operates with DSC compression enabled.
- Important symbols: `sw43408_panel` carries a `drm_dsc_config`; `sw43408_program()` sends the vendor sequence, packs a PPS with `drm_dsc_pps_payload_pack()`, programs it with `mipi_dsi_picture_parameter_set_multi()`, then enables compression with `mipi_dsi_compression_mode_ext_multi()`.
- Configuration/integration: bulk supplies are `"vddi"` and `"vpnl"` with configured load currents; the driver creates its own DCS-backlight device, uses a reset GPIO, marks `prepare_prev_first`, and hard-codes DSI to 4 lanes RGB888 in LPM.
- Runtime flow: `prepare()` enables supplies, performs a reset pulse sequence, runs the programming flow, and powers off on failure; `unprepare()` turns display off, enters sleep, asserts reset, and disables regulators.
- Risks: DSC is not optional here; link/panel configuration depends on careful ordering of LPM, PPS transmission, and compression enable; the vendor sequence is long and opaque, so regressions are likely to be timing/order sensitive.
- Study notes: this file is the most ABI/tooling-relevant of the set because it exercises DRM DSC structures, PPS packing, and DSI compression-mode APIs rather than plain init tables.
