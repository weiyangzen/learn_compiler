# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3188.c

Source group: `group-001166-5801bc4ecb2f`
Grouped report: `Docs/researches/groups/group-001166-5801bc4ecb2f_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3188.c`
Purpose: Combined driver for RK3066A and RK3188/RK3188A families. It shares a large common branch table, then applies SoC-specific PLL sets, CPU divider rules, and extra branches.

Important symbols/configuration:
- `rk3188_pll_rates[]` is much broader than the RK30xx fractional tables and includes many `RK3066_PLL_RATE_NB(...)` entries; `rk3188_clk_init()` later sets `rate->nb = 1` for all defined rate-table entries on RK3188.
- Two CPU-rate models exist: `rk3066_cpuclk_rates`/`rk3066_cpuclk_data` and `rk3188_cpuclk_rates`/`rk3188_cpuclk_data`, reflecting different divider layouts.
- `common_clk_branches[]` carries the base tree; `rk3066a_clk_branches[]` and `rk3188_clk_branches[]` provide SoC-specific additions.
- `rk3066_pll_clks[]` and `rk3188_pll_clks[]` differ in PLL mode/status bit positions.
- `rk3188_critical_clocks[]` protects core/peri/interconnect clocks across both families.

Dependencies:
- CCF, Rockchip `"clk.h"`, and `dt-bindings/clock/rk3188-cru-common.h`.
- DT compatibles `"rockchip,rk3066a-cru"`, `"rockchip,rk3188a-cru"`, and `"rockchip,rk3188-cru"`.

Integration role:
- `rk3188_common_clk_init()` registers shared branches, soft reset, and restart support.
- `rk3066a_clk_init()` and `rk3188a_clk_init()` add SoC-specific PLLs/branches/armclk and then publish the provider.
- `rk3188a_clk_init()` additionally reparents `aclk_cpu_pre` to `gpll` after registration, preserving rate; `rk3188_clk_init()` first annotates all PLL rate entries with `nb = 1` and then delegates to `rk3188a_clk_init()`.

Risks:
- Post-registration clock surgery in `rk3188a_clk_init()` (`__clk_lookup`, `clk_set_parent`, `clk_set_rate`) means boot behavior depends on runtime reparenting succeeding.
- The same file supports materially different clock topologies; edits to shared branch names can affect multiple compatibles.
- `rk3188_clk_init()` mutates static rate-table entries in place before init; that is subtle shared state and easy to miss in review.

Study notes:
- This file is the clearest example here of Rockchip’s evolution path: common clock graph plus SoC-specific CPU/PLL semantics.
- Watch the distinction between RK3066A’s read-only/div-table CPU subtree and RK3188’s `aclk_cpu_pre` reparent model.
- The GRF status offsets differ (`RK3066_GRF_SOC_STATUS` vs `RK3188_GRF_SOC_STATUS`), so PLL registration is variant-sensitive even with shared macros.
