# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3568.c

Source group: `group-001168-01592adc8970`
Grouped report: `Docs/researches/groups/group-001168-01592adc8970_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3568.c`
Purpose: RK3568 clock driver covering both main CRU and PMUCRU. It adds explicit CPU clock rate management, separate PMU PLL/branch registration, critical-clock protection, and a broader clock tree than RK3562.

Important symbols/configuration:
- `rk3568_pll_rates[]` is a richer PLL rate table than RK3562, including extra video/audio-friendly frequencies.
- CPU clock programming is explicit:
- `rk3568_cpuclk_rates[]` maps ARM parent rates to divider programming sequences.
- `RK3568_CLKSEL1..4` and `RK3568_CPUCLK_RATE(...)` build register writes for core, ACLK, ATCLK, GIC, PCLK, and periph clocks.
- `rk3568_cpuclk_data` describes per-core divider/mux fields for `rockchip_clk_register_armclk(...)`.
- Separate PLL arrays exist for PMU (`rk3568_pmu_pll_clks[]` with `ppll/hpll`) and main CRU (`rk3568_pll_clks[]` with `apll/dpll/gpll/cpll/npll/vpll`).
- Large `PNAME(...)` inventory models complex parent choices for ARMCLK, I2S/SPDIF/AUDPWM, USB480M, GMAC, SD/eMMC/SFC, PCIe/PHY refs, PMU refs, and VOP/display.
- Fractional mux helper branches exist for I2S, SPDIF, audio PWM, all UARTs, UART0 in PMU, and RTC32K PMU.
- `rk3568_clk_branches[]` defines the main SoC tree; `rk3568_clk_pmu_branches[]` defines PMU-local clocks and PHY references.
- `rk3568_cru_critical_clocks[]` and `rk3568_pmucru_critical_clocks[]` explicitly protect always-on clocks after registration.

Dependencies:
- Common clock framework, Rockchip `clk.h`, DT bindings `dt-bindings/clock/rk3568-cru.h`, OF mapping, and reset/restart helpers.
- `rockchip_clk_register_armclk()` is a notable additional dependency versus simpler table-only CRU drivers.

Integration role:
- `rk3568_pmu_clk_init()` handles `"rockchip,rk3568-pmucru"`: map PMU CRU, register PMU PLLs/branches, register soft resets, protect PMU critical clocks, publish provider.
- `rk3568_clk_init()` handles `"rockchip,rk3568-cru"`: map main CRU, register PLLs, register `armclk`, register main branches, soft resets, restart notifier, critical clocks, provider.
- Match table plus builtin platform driver supports both compatibles in one driver, while `CLK_OF_DECLARE` also enables early setup.

Risks:
- Main and PMU clock domains are separate but coupled; parent-name mistakes across domains would be easy to introduce.
- CPU clock tables are more fragile than plain peripheral gates because divider sequencing directly affects core and interconnect timing.
- Many clocks are protected or ignore-unused; removing those flags can cause suspend/boot/runtime regressions.
- Parent arrays occasionally include dummy/alternate names and muxes with `CLK_SET_RATE_NO_REPARENT`; behavior depends heavily on preserving exact parent order.

Study notes:
- This file is a good reference for Rockchip ARMCLK integration on top of the generic branch-table pattern.
- Compare the PMU branch table with the main branch table to understand how always-on/low-power islands are modeled separately.
- The audio and GMAC paths are good examples of multi-stage clock construction: fixed-div outputs -> source composite -> fracmux/factors -> external-facing muxes.
