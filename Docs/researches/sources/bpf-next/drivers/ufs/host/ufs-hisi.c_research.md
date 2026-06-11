# Research: sources/bpf-next/drivers/ufs/host/ufs-hisi.c

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-hisi.c`
- Purpose: HiSilicon Hixxxx platform variant driver implementing sysctrl sequencing, PHY/link setup, power-mode tuning, and suspend/resume handling.
- Important symbols: `ufs_hisi_soc_init()` and `ufs_hisi_clk_init()` bring up power, refclk, and resets through sysctrl registers; `ufs_hisi_link_startup_pre_change()` writes extensive vendor DME attributes and disables auto-hibern8/LCC; `ufs_hisi_check_hibern8()` polls MPHY TX FSM states; SoC entry points are `ufs_hi3660_init()` and `ufs_hi3670_init()` with the latter setting `UFS_HISI_CAP_PHY10nm`.
- Dependencies: relies on private sysctrl MMIO resource index 1, reset control `"rst"`, UIC attribute constants, ufshcd PM hooks, and DT compatibles `hisilicon,hi3660-ufs` / `hi3670-ufs`.
- Integration role: variant ops provide init, link-startup hooks, power negotiation, and suspend/resume, while generic `ufshcd_pltfrm_init()` owns host creation.
- Risks: many DME operations ignore individual errors; several magic MIB numbers lack symbolic names; `ufs_hisi_check_hibern8()` returns `-1` instead of a standard errno on invalid state; suspend logic differs between runtime and system PM and tracks its own `in_suspend` bit.
- Study notes: compared with Exynos/MediaTek, HiSilicon’s visible logic is narrower and more concentrated in sysctrl/reset orchestration plus one large link-startup recipe.
