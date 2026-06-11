# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6779.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779.c`
- Purpose: MT6779 main clock driver covering `apmixed`, `topckgen`, and `infracfg_ao`. It defines PLLs, fixed/factor clocks, top-level mux trees, audio composite dividers, and large infra gate tables, then exposes them through OF clock providers.
- Important symbols/config: `top_fixed_clks`, `top_divs`, many `*_parents[]` arrays, `top_muxes`, `top_aud_muxes`, `top_aud_divs`, `infra_clks`, `apmixed_clks`, `plls`; critical paths are explicitly marked with `CLK_IS_CRITICAL` (`axi_sel`, `spm_sel`, `sspm_sel`, `apmixed_appll26m`). Probes split by compatible string via `of_match_clk_mt6779` and `clk_mt6779_probe()`.
- Dependencies/integration: Uses MediaTek common clock helpers from `clk-gate.h`, `clk-mtk.h`, `clk-mux.h`, `clk-pll.h`; clock IDs come from `dt-bindings/clock/mt6779-clk.h`. `clk_mt6779_top_probe()` maps registers, registers mux/composites with `mt6779_clk_lock`; infra uses generic `mtk_clk_simple_probe`.
- Risks: This file is table-heavy and tightly coupled to register offsets and parent-name strings; any typo silently misroutes clocks. Several gate parents reference clocks defined elsewhere in the tree, so registration order and DT partitioning matter. There is no visible unregister path for the arch-initcall drivers.
- Study notes: Read as three subsystems: PLL roots, top clock selection fabric, then consumer-domain gates. Follow parent-name strings to understand dataflow from PLLs to buses/peripherals.
