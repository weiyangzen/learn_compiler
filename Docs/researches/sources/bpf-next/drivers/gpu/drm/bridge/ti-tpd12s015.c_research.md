# Research: sources/bpf-next/drivers/gpu/drm/bridge/ti-tpd12s015.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/ti-tpd12s015.c`
- Purpose: bridge for TI TPD12S015 HDMI level shifter/ESD protector, mainly exposing HPD and controlling level shifter / charge pump GPIOs.
- Important symbols/config: `tpd12s015_attach()` requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, attaches downstream bridge, enables `ls_oe_gpio`, and waits for DC-DC startup; `tpd12s015_detect()` reads `hpd_gpio`; optional threaded IRQ calls `drm_bridge_hpd_notify()`.
- Dependencies/integration/risk/study notes: platform driver using DT graph and indexed GPIOs; integration role is an HDMIA bridge that contributes detect/HPD behavior ahead of the next bridge; risks are strict GPIO index ordering in DT, no error recovery once LS output is enabled, and very thin functionality beyond HPD/power gating.
