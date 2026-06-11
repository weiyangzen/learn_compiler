# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/Kconfig

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/Kconfig`
- Purpose: Kconfig menu for i.MX bridge drivers and helpers.
- Important symbols/config: defines build switches for legacy bridge, HDMI TX/PAI/PVI, multiple LDB/pixel-link blocks, and i.MX93 MIPI DSI; uses `select`/`imply` to pull DRM/PHY/REGMAP dependencies.
- Dependencies/integration: gates compilation of `drivers/gpu/drm/bridge/imx/*` objects and their subsystem prerequisites.
- Risks/study notes: `DRM_IMX8MP_DW_HDMI_BRIDGE` only implies, not selects, some companion blocks; build coverage for many entries is `OF` + `COMMON_CLK` + platform-specific infra.
