# Research: sources/bpf-next/drivers/clk/tegra/clk-super.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-super.c`
- Purpose: generic Tegra “super clock” support for clocks whose parent selection depends on run/idle state and may include an attached fractional divider.
- Important symbols: `SUPER_STATE_*`, `SUPER_STATE_MASK`, `SUPER_LP_DIV2_BYPASS`, `TEGRA_DIVIDER_2`, `TEGRA210_CPU_CLK`, and hard-coded CPU PLLP source IDs `CCLK_SRC_PLLP_OUT0/OUT4`.
- Core behavior: `clk_super_get_parent()` reads the active state slot and decodes the source; `clk_super_set_parent()` updates the active slot, handles the PLLX direct vs `/2` bypass bit, and optionally enables/disables Tegra210 PLLP CPU branches around source changes.
- Divider path: `tegra_clk_super_ops` wraps a mux plus `frac_div` block at `reg + 4`; `determine_rate()`, `recalc_rate()`, `set_rate()`, and `restore_context()` delegate to `super->div_ops`.
- Dependencies/integration: depends on `struct tegra_clk_super_mux`, `tegra_clk_frac_div_ops`, `tegra_clk_dev_register()`, and `tegra_clk_set_pllp_out_cpu()`. `tegra_clk_register_super_mux()` creates mux-only clocks; `tegra_clk_register_super_clk()` creates mux+divider clocks.
- Risks: `BUG_ON()` if the hardware state is not `RUN` or `IDLE`; the div2/pllx path rejects transitions when already on PLLX/div2; parent changes are tightly coupled to hardware semantics and small timing delays (`udelay(2)`).
- Study notes: this file is the reusable foundation that later CPU-specific code wraps rather than duplicating state-machine logic.
