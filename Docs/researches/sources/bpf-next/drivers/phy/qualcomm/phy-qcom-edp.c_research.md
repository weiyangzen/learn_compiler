# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-edp.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-edp.c`
- Purpose: Qualcomm DP/eDP PHY driver with versioned PLL programming backends (v4/v6/v8), link training voltage/pre-emphasis handling, and exported PHY-derived clocks.
- Important symbols: `struct qcom_edp`, `struct qcom_edp_phy_cfg`, `struct phy_ver_ops`, swing/pre-emphasis tables, `qcom_edp_phy_init()/configure()/power_on()/set_mode()`, and the two clock providers `dp_link_hw` / `dp_pixel_hw`.
- Dependencies/integration: uses four MMIO regions (`edp`, `tx0`, `tx1`, `pll`), bulk clocks, two regulators, DP configure options (`struct phy_configure_opts_dp`), internal QSERDES register headers, generic PHY provider registration, and `devm_of_clk_add_hw_provider()` to feed display clock consumers.
- Risks/study notes: only link rates 1620/2700/5400/8100 are handled. The init path enables supplies/clocks before version callbacks like `com_clk_fwd_cfg()` and `com_bias_en_clkbuflr()`, but visible early returns there do not unwind already-enabled resources. Power-on behavior also assumes `dp_opts` was configured first.
