# Research: sources/bpf-next/drivers/phy/starfive/phy-jh7110-dphy-tx.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/starfive/phy-jh7110-dphy-tx.c`
- Purpose: JH7110 MIPI D-PHY TX driver with a large bitrate-to-register lookup table.
- Important symbols: `reg_configs[]` maps aligned HS bitrates to PLL/timing values; `stf_dphy_configure()` rounds bitrate up to 10 MHz and programs lane swap, HS resistors, PLL, and timing registers; `stf_dphy_validate()` only accepts `PHY_MODE_MIPI_DPHY`.
- Dependencies/config: `txesc` clock, `"sys"` reset, runtime PM, match-data lane map.
- Integration role: provider for MIPI DSI/CSI TX-style users needing MIPI D-PHY configuration.
- Risks/study notes: unknown bitrates fall back to table index 0 because `stf_dphy_get_config_index()` returns 0 on miss, so unsupported rates silently use 160 MHz settings. `opts` validation is minimal beyond mode checking.
