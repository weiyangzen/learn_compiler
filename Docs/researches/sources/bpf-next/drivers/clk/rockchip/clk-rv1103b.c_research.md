# Research: sources/bpf-next/drivers/clk/rockchip/clk-rv1103b.c

Source group: `group-001169-760bb3e7779c`
Grouped report: `Docs/researches/groups/group-001169-760bb3e7779c_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rv1103b.c`

- Purpose: RV1103B CRU driver defining a smaller clock tree with two PLLs, one ARM clock, PMU/peripheral/video/NPU domains, and direct PVTPLL source selection at init time.
- Important symbols/configuration: `rv1103b_pll_rates` is intentionally short; `rv1103b_cpuclk_rates` plus `RV1103B_CLKSEL0/1` encode ARM-side bus/debug divider settings per CPU rate; `rv1103b_pll_clks` uses `pll_rk3328`; `rv1103b_armclk` is a mux over `armclk_gpll` and `clk_core_pvtpll`; many top-level dividers (`clk_gpll_div24/div12/div6/...`) are materialized as named clocks and then reused as parents.
- Dependencies: common clock framework, DT IDs from `rockchip,rv1103b-cru.h`, Rockchip helper macros from `clk.h`, plus register macros such as `RV1103B_*CLKSEL_CON`/`CLKGATE_CON`. The file also writes raw registers with `writel_relaxed()`, not only helper registration calls.
- Integration role: `rv1103b_clk_init()` is registered through `CLK_OF_DECLARE`; it maps the CRU, registers PLLs, registers all branches, installs the multi-PLL ARM clock via `rockchip_clk_register_armclk_multi_pll`, adds a restart notifier, exposes the OF provider, then forces several PVTPLL source selects for core/NPU/VI/VEPU domains.
- Risks: direct post-registration writes (`PVTPLL_SRC_SEL_PVTPLL`) mean init ordering matters and the mux state is partly outside the declarative branch tables. There is also heavy reuse of divided GPLL outputs, so bad parent rates or divider assumptions would propagate widely.
- Study notes: this file is a good example of a compact Rockchip clock driver where the topology is flatter and more domain-centric than RK3588. Pay attention to the distinction between ordinary root clocks and PVTPLL-backed roots selected only at the end of init.
