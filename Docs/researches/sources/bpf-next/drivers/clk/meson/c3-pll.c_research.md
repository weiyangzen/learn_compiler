# Research: sources/bpf-next/drivers/clk/meson/c3-pll.c

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/c3-pll.c`
- Purpose: describes the C3 PLL/derived fixed-clock controller and registers it as `compatible = "amlogic,c3-pll-clkc"`.
- Important symbols/config: fixed divided outputs from `fix` (`c3_fclk_50m`, `c3_fclk_div2`, `c3_fclk_div2p5`, `c3_fclk_div3`, `c3_fclk_div4`, `c3_fclk_div5`, `c3_fclk_div7`); programmable PLLs `c3_gp0_pll_dco/gp0_pll`, `c3_hifi_pll_dco/hifi_pll`, `c3_mclk_pll_dco/mclk_pll_od/mclk_pll`; audio-style mux/div/gate outputs `mclk0` and `mclk1`; ID table `c3_pll_hw_clks[]`.
- Dependencies: relies on the generic PLL engine in `clk-pll.h` and regmap div/gate ops in `clk-regmap.h`; uses DT clock IDs from `amlogic,c3-pll-clkc.h`.
- Integration role: provides core frequency sources used by the peripheral driver through firmware parent names like `fix`, `gp0_pll`, `hifi_pll`, and `mclk*`.
- Risks: divider tables encode hardware quirks explicitly, e.g. GP0 OD supports only up to `/32`, and `mclk_pll` treats both register values `0` and `1` as divide-by-1. PLL bring-up depends on hard-coded init sequences, so wrong values or ordering would misprogram silicon rather than fail safely.
- Study notes: this file is mostly a declarative consumer of the reusable PLL framework. Compare it with `g12a.c` to see the same `meson_clk_pll_data` machinery reused across SoCs.
