# Research: sources/bpf-next/drivers/phy/samsung/phy-samsung-ufs.h

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-samsung-ufs.h`
- Purpose: shared Samsung UFS PHY ABI/header defining calibration table formats, power-mode descriptors, helper macros, core structs, and exported SoC drvdata declarations.
- Important symbols: `struct samsung_ufs_phy_cfg`, `struct samsung_ufs_phy_drvdata`, `struct samsung_ufs_phy`, macros `PHY_COMN_REG_CFG`, `PHY_TRSV_REG_CFG_OFFSET`, `PWR_MODE_*`, and inline `samsung_ufs_phy_ctrl_isol()`.
- Dependencies: generic PHY types and regmap; consumed by the shared frontend and all SoC-specific UFS files.
- Integration role: establishes the contract between table-only SoC backends and `phy-samsung-ufs.c`, including optional hooks `wait_for_cal` and `wait_for_cdr`.
- Risks: header exposes power-mode encoding machinery (`desc`, `PWR_MODE_*`) that the visible frontend does not currently interpret, which can mislead readers into assuming state+mode filtering exists here.
- Study notes: `CFG_TAG_MAX` covers the four main calibration states, while hibern8 notifications use separate indices `CFG_POST_HIBERN8_ENTER` and `CFG_PRE_HIBERN8_EXIT`.
