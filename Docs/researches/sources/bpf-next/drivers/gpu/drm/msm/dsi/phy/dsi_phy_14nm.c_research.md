# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_14nm.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy_14nm.c`
- Purpose: 14nm DSI PHY/PLL implementation with custom bonded-mode-aware post-divider clocks and per-lane timing programming.
- Important symbols: `struct dsi_pll_14nm` plus `struct dsi_pll_14nm_postdiv` implement VCO and N1/N2 post-divider clocks; `dsi_pll_14nm_config_init()`, `pll_14nm_ssc_calc()`, `pll_14nm_dec_frac_calc()`, and `pll_14nm_calc_vco_count()` derive PLL programming values; `dsi_14nm_dphy_set_timing()` writes lane-local timing registers; `dsi_14nm_phy_enable()` programs all five lanes and mode-specific PLL source selection.
- Dependencies/configuration: uses generated register definitions from `dsi_phy_14nm.xml.h`; timing comes from `msm_dsi_dphy_timing_calc_v2()`; multiple `msm_dsi_phy_cfg` variants mainly differ by regulator load and `io_start[]`.
- Integration role: exports 14nm cfg variants for several SoCs and supplies save/restore hooks that preserve VCO plus post-divider state; post-divider writes propagate to the slave PLL in bonded mode, unlike newer PHYs.
- Risks: bring-up and lock detection are timing-sensitive and use many hard-coded delays; bonded-mode behavior depends on the global `pll_14nm_list[]`; some configs omit regulator tables entirely (`2290`), so callers must respect `num_regulators`.
- Study notes: clock topology is simpler than 10nm/7nm but divider writes are custom because slave and master dividers must stay synchronized; `PHY_14NM_CKLN_IDX` is treated specially in lane timing.
