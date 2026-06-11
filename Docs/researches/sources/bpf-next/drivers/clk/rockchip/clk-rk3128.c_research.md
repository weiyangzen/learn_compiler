# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3128.c

Source group: `group-001166-5801bc4ecb2f`
Grouped report: `Docs/researches/groups/group-001166-5801bc4ecb2f_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3128.c`
Purpose: Shared RK3126/RK3128 CRU driver. It factors common PLL/CPU/branch definitions into shared init, then layers small SoC-specific branch tables on top.

Important symbols/configuration:
- `rk3128_pll_rates[]`, `rk3128_cpuclk_rates[]`, and `rk3128_cpuclk_data` define the main operating points and core register layout.
- `common_clk_branches[]` holds most of the tree, including DDR/core/peri/video/audio/UART/MMC/GMAC/power domains.
- `rk3126_clk_branches[]` and `rk3128_clk_branches[]` add the small delta between the two SoCs.
- `rk3128_common_clk_init()` centralizes CRU mapping, provider creation, PLL registration, armclk registration, soft reset, and restart registration.
- `rk3128_critical_clocks[]` is shared across both variants.

Dependencies:
- CCF + Rockchip `"clk.h"`.
- `dt-bindings/clock/rk3128-cru.h`.
- DT compatibles `"rockchip,rk3126-cru"` and `"rockchip,rk3128-cru"`.

Integration role:
- `rk3126_clk_init()` and `rk3128_clk_init()` compute SoC-specific max clock IDs, call the common init, register only their delta branches, protect critical clocks, and publish the provider.
- The split reduces duplication while keeping one driver file for both compatibles.

Risks:
- The common/variant split means register or clock-ID changes must be checked against both SoCs; a shared edit can accidentally break one variant only.
- `rk3128_common_clk_init()` sizes the provider with `max(common_nr_clks, soc_nr_clks)`; incorrect IDs in either table would create sparse/incorrect registration ranges.
- Several clocks are named similarly but sourced differently (`gpll_div2`, `gpll_div3`, `clk_24m`, multiple PLL-source muxes), so parent-selection mistakes are easy.

Study notes:
- This file is useful for seeing Rockchip’s “common branch table + variant delta” pattern.
- It also shows broader PLL fanout than RK3036, especially via `gpll_div2/gpll_div3` helper factors.
- The MMC sample/drive clocks use `RK3228_*` register macros here; that is deliberate in this snippet and worth checking in shared header definitions when tracing ABI/register layout.
