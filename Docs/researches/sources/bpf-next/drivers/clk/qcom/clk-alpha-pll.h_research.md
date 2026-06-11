# Research: sources/bpf-next/drivers/clk/qcom/clk-alpha-pll.h

Source group: `group-001124-dd8173b13b8f`
Grouped report: `Docs/researches/groups/group-001124-dd8173b13b8f_research.md`

## `sources/bpf-next/drivers/clk/qcom/clk-alpha-pll.h`
- Declares the Alpha PLL family ABI: type enums, register-slot enums, `clk_alpha_pll` / `clk_alpha_pll_postdiv` / `alpha_pll_config`, exported ops, and configure helpers.
- Important configuration points are the alias-heavy type enum, `SUPPORTS_*` feature flags, `pll_vco` tables, and the large `alpha_pll_config` struct that carries all per-family register programming values.
- Study notes: aliases like `CLK_ALPHA_PLL_TYPE_LUCID = CLK_ALPHA_PLL_TYPE_TRION` are intentional compatibility shims; callers must pair the right ops with the right table/config model; `flags` is only `u8`, so feature growth is constrained.
