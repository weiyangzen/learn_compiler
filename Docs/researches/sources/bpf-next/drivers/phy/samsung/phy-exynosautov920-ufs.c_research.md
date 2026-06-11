# Research: sources/bpf-next/drivers/phy/samsung/phy-exynosautov920-ufs.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynosautov920-ufs.c`
- Purpose: ExynosAuto v920 UFS PHY data plus a custom CDR lock recovery routine.
- Important symbols/config: `PHY_TRSV_REG_CFG_AUTOV920`, `exynosautov920_pre_init_cfg`, `exynosautov920_pre_pwr_hs_cfg`, `exynosautov920_ufs_phy_wait_cdr_lock()`, exported `exynosautov920_ufs_phy`.
- Dependencies: `phy-samsung-ufs.h`, direct MMIO polling/delay via helpers used by the shared frontend.
- Integration role: augments the generic UFS PHY state machine with a SoC-specific post-HS routine that toggles CDR enable registers until lock is observed.
- Risks: retry loop is fixed at `100 * 2 * 40us` plus config writes; if timing margins change, failures become hard timeouts with minimal diagnostics.
- Study notes: unlike the generic lock helper, this one reads a dedicated PMA lock register per lane and applies corrective writes on failure.
