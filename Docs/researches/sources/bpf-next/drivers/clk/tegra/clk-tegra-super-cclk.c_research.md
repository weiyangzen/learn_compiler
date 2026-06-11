# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra-super-cclk.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra-super-cclk.c`
- Purpose: CPU-clock-specific wrapper around the generic super-clock logic, adding Tegra CPU-parent policy and PLLX rate-change handling.
- Important symbols: logical parent indices `PLLP_INDEX = 4`, `PLLX_INDEX = 8`, `SUPER_CDIV_ENB`, `TSENSOR_SLOWDOWN`, globals `cclk_super` and `cclk_on_pllx`.
- Core behavior: thin wrappers reuse `tegra_clk_super_ops` for parent/rate operations. `cclk_super_recalc_rate()` additionally halves the effective rate if thermal slowdown is active and, for PLLX parent, bypasses the generic divider path. `cclk_super_determine_rate()` prefers PLLP for rates it can satisfy, otherwise rounds against PLLX.
- Integration role: `tegra_clk_register_super_cclk()` creates the CCLK object and disables the hardware skipper/div2 block by clearing `SUPER_CDIV_ENB`. `tegra_cclk_pre_pllx_rate_change()` and `tegra_cclk_post_pllx_rate_change()` temporarily move CPU off PLLX during PLLX retuning.
- Dependencies: built on `struct tegra_clk_super_mux`, `tegra_clk_super_ops`, and `tegra_clk_frac_div_ops`.
- Risks: singleton design (`cclk_super`) only supports one registered CCLK; hard-coded parent indices must match the parent list supplied by callers; thermal slowdown is only modeled as `/2`.
- Study notes: this file encodes policy, not just register plumbing. The main policy is “use PLLP when possible to save power, use PLLX only when necessary.”
