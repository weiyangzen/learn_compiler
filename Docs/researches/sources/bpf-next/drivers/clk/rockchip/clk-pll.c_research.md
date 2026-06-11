# Research: sources/bpf-next/drivers/clk/rockchip/clk-pll.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-pll.c`
- Purpose: major Rockchip PLL framework implementing multiple PLL generations/types (`rk3036`, `rk3066`, `rk3328`, `rk3399`, `rk3588`, `rk3588_core`, `rk3588_ddr`) with recalc, rate selection, power control, locking, and composite mux-on-top registration.
- Important symbols: `struct rockchip_clk_pll`; common table lookup `rockchip_get_pll_settings()` and `rockchip_pll_determine_rate()`; type-specific parameter readers/setters like `rockchip_rk3036_pll_get_params()`, `rockchip_rk3066_pll_set_params()`, `rockchip_rk3399_pll_set_params()`, `rockchip_rk3588_pll_set_params()`; final registration entrypoint `rockchip_clk_register_pll()`.
- Dependencies/config: Linux CCF, regmap polling for some families, MMIO polling for others, Rockchip provider context from `clk.h`, and per-SoC PLL rate tables.
- Integration role: shared PLL backend used by Rockchip SoC clock-tree files. It typically creates two clocks: a hidden actual PLL (`pll_<name>`) and a visible mux clock (`name`) that switches between slow/normal/deep parents around PLL changes.
- Risks: type-specific behavior is complex and partly inconsistent by family. Several setters recursively call themselves to restore old params on failure. `rockchip_clk_register_pll()` assumes parent ordering conventions and hardcodes visible-parent layout (`xin24m`, pll-output, `xin32k`). Correctness depends heavily on accurate rate tables and mode register metadata.
- Study notes: the visible exported clock is usually the mux, not the raw PLL. Understanding that indirection is key when tracing rate changes or parent selection in Rockchip clock trees.
