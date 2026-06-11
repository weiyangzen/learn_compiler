# Research: sources/bpf-next/drivers/ufs/host/ufs-sprd.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-sprd.c`
- Purpose: Unisoc/Spreadtrum UFS platform variant driver for `ums9620`, handling reset/syscon/regulator discovery, PHY bring-up, crypto enable through secure monitor, and Hibern8 refclk control.
- Important symbols/config: `n6_ufs` is the baked-in per-SoC descriptor carrying reset/syscon/vreg names and the variant ops; `ufs_sprd_common_init()` sets generic caps/quirks and parses DT resources; `sprd_ufs_n6_hce_enable_notify()` performs the main pre/post-HCE sequencing.
- Dependencies: `ufshcd_pltfrm`, reset/regmap/regulator APIs, ARM SMCCC for secure crypto enable, and Unipro DME attribute programming.
- Integration role: OF match data passes `n6_ufs.ufs_hba_sprd_vops` into `ufshcd_pltfrm_init()`. Runtime behavior includes device reset, suspend hook, power-change adaptation config, and Hibern8 notifications that toggle reference clock sources in syscon space.
- Risks: several DME operations ignore errors; secure monitor failure disables crypto by clearing `hba->caps`; `ufs_sprd_get_priv_data()` warns but still dereferences `host->priv`; HCE flow retries host enable/reset with fixed delays.
- Study notes: read `ufs_sprd_common_init()`, `ufs_sprd_n6_key_acc_enable()`, `ufs_sprd_n6_phy_init()`, and `sprd_ufs_n6_h8_notify()` to understand the SoC coupling.
