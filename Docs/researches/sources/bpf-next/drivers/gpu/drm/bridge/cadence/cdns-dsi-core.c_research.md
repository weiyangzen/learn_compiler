# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-dsi-core.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-dsi-core.c`
- Purpose: Cadence MIPI DSI host/DRM bridge driver; owns register programming, D-PHY bring-up, bridge atomic hooks, host attach/detach, direct-command transfers, IRQ handling, PM, and platform-driver probe/remove.
- Important symbols/config: large register/bitfield map for MCTL/VID/CMD/DPHY blocks; `cdns_dsi_bridge_state` caches computed `cdns_dsi_cfg`; `cdns_dsi_mode2cfg()` converts DPI timings to packetized DSI timings; `cdns_dsi_check_conf()` validates PHY config via `phy_mipi_dphy_get_default_config()` and `phy_validate()`.
- Dependencies/integration: DRM bridge + atomic APIs, MIPI DSI host APIs, generic PHY/DPHY APIs, runtime PM, clocks/reset, OF graph bridge discovery, optional `platform_ops` hooks for SoC wrappers.
- Risks/study notes: timing math is hardware-specific and sensitive to mode flags/EOT behavior; enable/disable ordering is deliberately shifted to `pre_enable`/`post_disable` to avoid color-shift glitches; `cdns_dsi_transfer()` waits for completion but does not check timeout return before reading status, so debugging failed reads/writes should inspect IRQ/status paths first.
