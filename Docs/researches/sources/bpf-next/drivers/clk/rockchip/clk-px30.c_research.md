# Research: sources/bpf-next/drivers/clk/rockchip/clk-px30.c

Source group: `group-001166-5801bc4ecb2f`
Grouped report: `Docs/researches/groups/group-001166-5801bc4ecb2f_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-px30.c`
Purpose: PX30 CRU/PMU clock driver. It declares PLL rate tables, CPU rate transitions, the full branch tree for core/DDR/VI/VO/VPU/peri/PMU domains, and registers both normal CRU and PMU CRU providers via `CLK_OF_DECLARE`.

Important symbols/configuration:
- `px30_pll_rates[]` and `px30_cpuclk_rates[]` encode supported PLL outputs and safe CPU-side divider settings; `px30_cpuclk_data` describes the armclk mux/divider register layout.
- `PNAME(...)` tables define parent topology for many muxes; these are the readable map of legal source relationships.
- `px30_pll_clks[]` covers `apll/dpll/cpll/npll`; `px30_pmu_pll_clks[]` covers PMU `gpll`.
- `px30_clk_branches[]` is the main CRU clock graph; `px30_clk_pmu_branches[]` is the PMU graph.
- `px30_cru_critical_clocks[]` marks clocks that must stay enabled across normal framework gating.

Dependencies:
- Linux common clock framework (`linux/clk-provider.h`) plus Rockchip helpers/macros from `"clk.h"`.
- Clock IDs from `dt-bindings/clock/px30-cru.h`.
- Device tree compatibles `"rockchip,px30-cru"` and `"rockchip,px30-pmucru"`.

Integration role:
- `px30_clk_init()` maps registers, sizes the clock table with `rockchip_clk_find_max_clk_id()`, registers PLLs, branches, armclk, soft-reset, restart notifier, and exposes the provider.
- `px30_pmu_clk_init()` does the same for the PMU-side register block.
- The file splits clocks cleanly between always-on/PMU resources and the main CRU, which matters for suspend and early boot sequencing.

Risks:
- The branch table is very large and register-bit dense; copy/paste mistakes are hard to spot and a wrong bit can silently affect unrelated hardware.
- Several clocks are tagged `CLK_IGNORE_UNUSED` or protected as critical; changing those lists can break boot, debug UART, DDR, or interconnect stability.
- Some clocks share parent names like `"dummy_cpll"` or use `CLK_SET_RATE_NO_REPARENT`; rate changes can be constrained in non-obvious ways.
- DDR and audio paths use mux+frac+gate combinations; fractional-parent interactions are a likely source of subtle rate bugs.

Study notes:
- This is a good reference for newer Rockchip clock-tree style: separate CRU/PMU providers, explicit parent-name arrays, and extensive `COMPOSITE_*` usage.
- Audio/UART/video clocks repeatedly follow the pattern `src -> frac -> mux -> gate`; understanding one instance helps with the rest.
- The CPU path is relatively compact: PLL rates, `PX30_CLKSEL0`, `px30_cpuclk_rates`, then `rockchip_clk_register_armclk()`.
