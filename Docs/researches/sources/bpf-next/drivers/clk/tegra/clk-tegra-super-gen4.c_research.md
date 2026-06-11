# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra-super-gen4.c

Source group: `group-001191-1f96ec3470ad`
Grouped report: `Docs/researches/groups/group-001191-1f96ec3470ad_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra-super-gen4.c`
- Purpose: SoC-generation-specific initialization for system and CPU “super clocks” on Tegra gen4/gen5-style hardware.
- Important symbols/configuration: `enum tegra_super_gen`, `struct tegra_super_gen_info`, parent lists for `sclk`, `cclk_g`, and `cclk_lp`, plus key register offsets like `CCLKG_BURST_POLICY`, `CCLKLP_BURST_POLICY`, `SCLK_BURST_POLICY`, `SYSTEM_CLK_RATE`, and `SCLK_DIVIDER`.
- Core behavior: `tegra_sclk_init()` registers either an explicit `sclk_mux` plus divider or a combined super mux, then builds `hclk` and `pclk` divider+gate chains. `tegra_super_clk_init()` registers `cclk_g`, `cclk_lp`, and optionally `pll_x`/`pll_x_out0`.
- Dependencies/integration: uses `tegra_clk_register_super_mux()`, Linux divider/gate registration, and Tegra PLL helpers (`tegra_clk_register_pllxc`, `tegra_clk_register_pllc_tegra210`). Wrapper entry points `tegra_super_clk_gen4_init()` and `_gen5_init()` select the parent topology.
- Risks: behavior is compile-time gated by `CONFIG_ARCH_TEGRA_*`; gen5 and gen4 differ in parent lists and flags, especially `TEGRA210_CPU_CLK` and `TEGRA_DIVIDER_2`; missing DT IDs short-circuit registration of optional clocks.
- Study notes: this file is an initialization matrix for shared super-clock hardware generations rather than a reusable clock type.
