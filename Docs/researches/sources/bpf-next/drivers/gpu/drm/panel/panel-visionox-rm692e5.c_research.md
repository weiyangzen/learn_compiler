# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-rm692e5.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-visionox-rm692e5.c`
- Purpose: Command-mode Visionox RM692E5 panel driver with DSC-enabled DSI bring-up, multi-refresh mode exposure, and 12-bit backlight handling.
- Important symbols/config: `visionox_rm692e5_on()` is a generated vendor-style DCS script; `ctx->dsc` is configured in probe for DSC 1.1, 540-pixel slices, 10 bpc, 8 bpp; `visionox_rm692e5_prepare()` powers/reset/init panel, then packs PPS via `drm_dsc_pps_payload_pack()` and enables compression with `mipi_dsi_compression_mode_ext_multi()`.
- Dependencies/integration/risks/study: depends on DRM DSC helpers, DSI host `dsi->dsc`, regulators/GPIO, and fixed modes at 120/90/60 Hz; `disable` and `unprepare` are split, so sleep/off happens before rails drop; main risks are opaque register script, exact reset delays, and lack of variant data despite a single compatible.
