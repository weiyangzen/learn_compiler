# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3ha8.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3ha8.c`
- Purpose: Samsung S6E3HA8 DSI panel driver for a DSC-only WQHD panel. It combines regulator/reset sequencing, vendor init, DSC configuration, PPS packet emission, and fixed 1440x2960 mode publication.
- Important symbols/config: `struct s6e3ha8` embeds `drm_dsc_config`; `s6e3ha8_amb577px01_wqhd_on()` enables compression, sets scaler/OMOK parameters, CASET/PASET, FFC, and default gamma/AID/VINT values; probe unconditionally assigns `dsi->dsc = &priv->dsc` and fills DSC 1.1 parameters (`slice_width=720`, `slice_height=40`, 8bpc, 8bpp with 4 fractional bits).
- Dependencies/integration/risks: integrates via `drm_dsc_pps_payload_pack()` and `mipi_dsi_picture_parameter_set_multi()`, so host-side DSC support is mandatory. No backlight object exists here. The prepare sequence sends PPS after vendor init and before enable; that ordering is a key study point for other DSC panel bring-up.
