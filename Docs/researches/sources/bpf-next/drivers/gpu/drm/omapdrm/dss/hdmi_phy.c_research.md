# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi_phy.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi_phy.c`
HDMI PHY support: lane parsing, lane mux/polarity programming, clock/voltage configuration, feature selection by SoC generation, and debug dump. Important functions are `hdmi_phy_parse_lanes()`, `hdmi_phy_configure()`, and `hdmi_phy_init()`, with per-version feature tables (`omap44xx_phy_feats`, `omap54xx_phy_feats`). Depends on register macros/types from `hdmi.h`, DSS debug logging, and platform resource mapping; integration role is to translate logical lane/bitclock setup into PHY register state before wrapper/core start video. Risks: lane mappings must match hardware pairing rules exactly, and clock-selection behavior varies subtly by SoC feature flags.
