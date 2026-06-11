# Research: sources/bpf-next/drivers/clk/rockchip/clk-rv1126b.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rv1126b.c`
Purpose: RV1126B clock-controller description and registration for the Rockchip CRU. It builds the SoC clock tree from static tables, wires reset/restart support, and publishes the provider to DT consumers.

- Important symbols: `rv1126b_pll_rates` defines supported PLL rates; `rv1126b_cpuclk_rates` defines CPU parent-rate to divider mappings; `PNAME(...)` arrays define mux parent sets; `rv1126b_pll_clks` and `rv1126b_clk_branches` are the core data tables; `rv1126b_clk_init()` performs mapping, registration, reset hookup, restart notifier registration, and final PVTPLL source programming.
- Configuration/mechanics: uses `CLK_MUX_HIWORD_MASK`, `CLK_DIVIDER_HIWORD_MASK`, and `CLK_GATE_HIWORD_MASK | CLK_GATE_SET_TO_DISABLE`, matching Rockchip hiword-write register semantics. Many clocks are marked `CLK_IS_CRITICAL`, so their default enable state matters for boot survival.
- Dependencies: relies on Rockchip helper APIs from `clk.c`/`clk.h`, DT clock IDs from `dt-bindings/clock/rockchip,rv1126b-cru.h`, and reset setup from `rv1126b_rst_init()`.
- Integration role: this is the SoC-specific consumer of the generic Rockchip clock framework. It registers both early with `CLK_OF_DECLARE(rv1126b_cru, ...)` and via a built-in platform driver using the same init callback.
- Risks: the branch/reset tables are very large and hand-maintained; a wrong register offset, mux parent order, or critical-clock flag can silently break whole domains. The explicit post-init `writel_relaxed()` calls force PVTPLL selection on several domain roots and should match hardware expectations exactly.
- Study notes: the clock tree is organized by domains (`pd_npu`, `pd_vepu`, `pd_vi`, `pd_vdo`, `pd_pmu`, etc.), which is the easiest way to read the file. The dual init entry points are worth checking when tracing probe/boot order.
