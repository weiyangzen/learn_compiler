# Research: sources/bpf-next/drivers/ufs/host/ufs-rockchip.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-rockchip.c`
- Purpose: Rockchip UFS platform driver for `rk3576`, implementing reset, PHY setup, PM policy, and basic UFS variant callbacks.
- Important symbols/config: `ufs_hba_rk3576_vops`; `ufs_rockchip_rk3576_phy_init()` programs both UniPro attributes and MPHY GRF/MMIO registers; `ufs_rockchip_set_pm_lvl()` forces both system/runtime PM defaults to level 5.
- Dependencies: `ufshcd` core, reset/clk/gpio/platform-resource mapping APIs, and helper macros from `ufs-rockchip.h`.
- Integration role: `ufs_rockchip_common_init()` maps controller/PHY resources and acquires clocks/GPIO/reset; `ufs_rockchip_hce_enable_notify()` does controller reset before HCE and DME reset/enable plus PHY init after HCE.
- Risks: PHY init ignores return codes from many `ufshcd_dme_set()` calls; `hba->quirks = ...` overwrites rather than ORs quirks; runtime resume resets the controller before delegating to `ufshcd_runtime_resume()`, which may be fragile if state assumptions change.
- Study notes: the driver is narrow and SoC-specific; most behavior lives in `ufs_rockchip_rk3576_phy_init()` and PM callbacks.
