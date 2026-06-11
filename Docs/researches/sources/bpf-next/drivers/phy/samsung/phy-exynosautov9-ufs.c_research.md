# Research: sources/bpf-next/drivers/phy/samsung/phy-exynosautov9-ufs.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynosautov9-ufs.c`
- Purpose: ExynosAuto v9 UFS PHY data tables for the shared Samsung UFS frontend.
- Important symbols/config: `PHY_TRSV_REG_CFG_AUTOV9`, `exynosautov9_pre_init_cfg`, `exynosautov9_pre_pwr_hs_cfg`, exported `exynosautov9_ufs_phy`.
- Dependencies: `phy-samsung-ufs.h`.
- Integration role: provides lane-offset-aware transceiver programming, one `ref_clk`, PMU isolation metadata, and generic CDR wait function hookup.
- Risks: no post-HS config table is provided, so all post-power-mode behavior depends on shared generic handling plus earlier tables.
- Study notes: the custom macro bakes a `0x50` lane offset, which is the main hardware layout difference vs earlier Exynos UFS PHYs.
