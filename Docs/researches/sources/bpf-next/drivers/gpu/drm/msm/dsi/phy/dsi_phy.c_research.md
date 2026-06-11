# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/phy/dsi_phy.c`
- Purpose: common MSM DSI PHY core providing timing calculators for several PHY generations, DT matching, probe/registration, runtime PM/regulator orchestration, PLL state save/restore, and debug snapshot support.
- Important symbols: `linear_inter()` and `S_DIV_ROUND_UP()` implement rounded interpolation used by all timing formulas; `msm_dsi_dphy_timing_calc*()` and `msm_dsi_cphy_timing_calc_v4()` fill `struct msm_dsi_dphy_timing`; `dsi_phy_dt_match[]` maps DT compatibles to per-process-node `msm_dsi_phy_cfg`; `dsi_phy_driver_probe()` wires MMIO regions, regulators, clocks, runtime PM, optional PHY-specific DT parsing, PLL init, and clock provider export.
- Dependencies/configuration: relies on `dsi_phy.h` contracts, DT property `phy-type` with `PHY_TYPE_CPHY`, optional `qcom,dsi-phy-regulator-ldo-mode`, PM clock helpers (`pm_clk_add("iface")`), and helpers like `msm_ioremap_size()`, `msm_disp_snapshot_add_block()`, `of_clk_hw_onecell_get`.
- Integration role: this is the single entry point all process-specific PHY implementations plug into via `msm_dsi_phy_cfg.ops`; `msm_dsi_phy_enable()`/`disable()` are the top-level lifecycle APIs used by the rest of the DSI stack and also propagate `shared_timings` back to callers.
- Risks: timing code is formula-heavy with many magic percentages and boundary cases; `v4` D-PHY path contains an explicit `TODO` saying calculations need verification against downstream; `enable()`/`restore_state()` ordering is delicate because PHY reset silently resets PLL registers; `dsi_phy_get_id()` depends on exact `io_start[]`/resource address matching.
- Study notes: compare v1/v2/v3/v4 timing outputs before touching per-node drivers; note that `clk_pre` sometimes exceeds register range and is encoded via `clk_pre_inc_by_2`; `snapshot()` intentionally skips PLL MMIO unless `pll_on` is true.
