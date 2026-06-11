# Research: sources/bpf-next/drivers/phy/samsung/phy-samsung-ufs.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-samsung-ufs.c`
- Purpose: shared Samsung UFS PHY frontend implementing the generic PHY ops, calibration state machine, clock handling, PMU isolation, and DT probe.
- Important symbols: `struct samsung_ufs_phy`, `samsung_ufs_phy_calibrate()`, `samsung_ufs_phy_wait_for_lock_acq()`, `samsung_ufs_phy_notify_state()`, `samsung_ufs_phy_probe()`, `samsung_ufs_phy_ops`.
- Configuration/register model: consumes SoC-specific `samsung_ufs_phy_drvdata` tables and calibration arrays, writing PMA registers lane-by-lane and advancing through `CFG_PRE_INIT -> CFG_POST_INIT -> CFG_PRE_PWR_HS -> CFG_POST_PWR_HS`.
- Dependencies: generic PHY, bulk clocks, syscon/regmap, DT-compatible match data, helper macros from `phy-samsung-ufs.h`.
- Integration role: all SoC-specific UFS files in this subset are pure data providers for this driver; probe maps PMA, resolves PMU syscon, gets clocks, creates one PHY, and registers it.
- Risks: `samsung_ufs_phy_config()` only writes transceiver registers for lane 1 and ignores higher lane counts entirely; calibration table entries carry a `desc` field, but this file never filters by power mode/series/gear, so all visible configs are applied unconditionally within a state.
- Study notes: hibern8 enter/exit support is optional and driven through `.notify_phystate`, separate from the main four-state calibration cycle.
