# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3399.c

Source group: `group-001167-946c742edc46`
Grouped report: `Docs/researches/groups/group-001167-946c742edc46_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3399.c`
Purpose: combined RK3399 main-CRU and PMU-CRU clock driver. It models the large SoC clock tree, dual CPU clusters, a separate PMU clock domain, and their init/probe glue.

Important symbols/configuration:
- `rk3399_pll_rates` is the shared PLL rate table; `rk3399_pll_clks[]` covers `lpll/bpll/dpll/cpll/gpll/npll/vpll`, while `rk3399_pmu_pll_clks[]` adds PMU-domain `ppll`.
- `rk3399_cpuclkl_*` and `rk3399_cpuclkb_*` define safe rate/divider programming for little and big clusters.
- `rk3399_clk_branches[]` is the main CRU topology; `rk3399_clk_pmu_branches[]` is the PMU-specific topology.
- Separate critical clock arrays (`rk3399_cru_critical_clocks`, `rk3399_pmucru_critical_clocks`) protect always-on paths in each domain.
- Special branch types stand out: `COMPOSITE_DDRCLK(... ROCKCHIP_DDRCLK_SIP)`, `COMPOSITE_FRACMUX_NOGATE`, and many `*_NOC`/performance-monitor gates.

Dependencies/integration:
- Depends on the Rockchip CCF helpers in `clk.h`, Linux OF/platform/regmap/property APIs, and `dt-bindings/clock/rk3399-cru.h`.
- The file exposes both `CLK_OF_DECLARE` hooks for `rockchip,rk3399-cru` / `rockchip,rk3399-pmucru` and a built-in platform driver with `of_match_table` dispatching to the same init routines.
- `rk3399_clk_init()` and `rk3399_pmu_clk_init()` each map a register block, register PLLs/branches, protect critical clocks, install resets, and publish the provider.

Risks:
- This file spans two register domains and two init paths, so naming or ownership mistakes can cross domains silently.
- Some definitions visibly share bits or repeat entries, for example duplicate names in critical-clock arrays; that suggests manual maintenance overhead.
- Many clocks rely on external hardware conventions documented only in comments, such as CIF/ISP mux behavior and GRF-controlled signal selection.
- The tree is deep and reused heavily; parent-rate propagation flags (`CLK_SET_RATE_PARENT`, `CLK_SET_RATE_NO_REPARENT`) matter a lot for display/audio correctness.

Study notes:
- Study the file in layers: PLLs, CPU clusters, main CRU branches, PMU branches, then the probe/registration glue.
- The PMU section is not just a subset; it owns independent timers, UART4, CM0S, GPIO, and 32k infrastructure.
- The presence of both `CLK_OF_DECLARE` and a built-in platform driver is a notable integration detail worth validating against the wider Rockchip clock subsystem.
