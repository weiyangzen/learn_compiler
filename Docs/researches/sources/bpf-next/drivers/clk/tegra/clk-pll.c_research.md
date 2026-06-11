# Research: sources/bpf-next/drivers/clk/tegra/clk-pll.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-pll.c`
This is the main Tegra PLL library: it defines common PLL bitfields, rate-calculation helpers, lock sequencing, SDM support, dynamic-ramp variants, and many registration entry points (`tegra_clk_register_pll*`) for standard PLLs plus PLLE/PLLU/PLLC/PLLRE/PLLSS/PLLM[B]. Important symbols include `_calc_rate()`, `_program_pll()`, `_get_table_rate()`, the `div_nmp` layouts, and the many SoC/PLL-specific enable paths that program auxiliary control, spread-spectrum, or PMC override state. Visible risks: several unexpected-platform cases still use `BUG()`/`WARN()` patterns instead of clean failures, parent lookup depends on pre-registered clocks via `__clk_lookup()`, and `tegra_clk_register_pllss()` writes `PLLSS_CTRL1_DEFAULT` to both `ext_misc_reg[1]` and `ext_misc_reg[2]`, which looks like a likely copy/paste error given the separate `PLLSS_CTRL2_DEFAULT` constant.
