# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_28nm.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_28nm.c`
- Purpose: 28nm DSI PHY and PLL implementation for HPM/LP/8226-style hardware, including several PLL lock sequences selected by quirks.
- Important symbols: `lpfr_lut[]` selects loop-filter resistance by VCO rate; `dsi_pll_28nm_clk_set_rate()` programs SDM/integer PLL parameters; `dsi_pll_28nm_vco_prepare_hpm()`, `_lp()`, and `_8226()` encode different power-up/lock sequences; `pll_28nm_register()` builds the exported clock tree; `dsi_28nm_phy_enable()` handles regulator mode selection, timing, lanes, and global test control.
- Dependencies/configuration: uses generated register headers for 28nm; quirks `DSI_PHY_28NM_QUIRK_PHY_LP` and `_8226` select power sequencing and some regulator behavior; common timing comes from `msm_dsi_dphy_timing_calc()`.
- Integration role: provides multiple cfg objects (`hpm`, `hpm_famb`, `lp`, `8226`, `8937`) differing in addresses and quirks; save/restore hooks preserve post-divider and byte-mux state across PHY resets.
- Risks: PLL setup mixes integer and fractional modes with many timing-sensitive delays; LP and 8226 variants use different, nontrivial retry loops; byte clock path depends on a mux living in `REG_DSI_28nm_PHY_PLL_VREG_CFG`, which is easy to overlook during state restore.
- Study notes: this file is a good example of quirks used to share one backend across several close-but-different revisions; compare to `28nm_8960` because both are “28nm” but have materially different PLL models.
