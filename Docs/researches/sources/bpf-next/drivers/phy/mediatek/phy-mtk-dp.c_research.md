# Research: sources/bpf-next/drivers/phy/mediatek/phy-mtk-dp.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-dp.c`
- Purpose: MediaTek DisplayPort PHY wrapper that initializes default lane drive parameters, exposes DP link-rate/SSC configuration, and supports software reset.
- Important symbols: `mtk_dp_phy_init()` bulk-writes six driving parameter words to all four lanes; `mtk_dp_phy_configure()` interprets `phy_configure_opts_dp` link rates 1620/2700/5400/8100; `mtk_dp_phy_reset()` toggles `DP_GLB_SW_RST_PHYD`.
- Dependencies/integration: relies on a `struct regmap *` passed via `dev->platform_data`, not on DT resources; creates a generic PHY but only registers a lookup when there is no OF node.
- Risks: probe fails if platform data is absent; link-rate handling hard-fails unknown values and assumes caller set `opts->dp.set_rate`; no MMIO mapping or provider registration occurs here, so some external parent driver must instantiate it correctly.
- Study notes: this is effectively a PHY personality layer over someone else’s register map ownership.
