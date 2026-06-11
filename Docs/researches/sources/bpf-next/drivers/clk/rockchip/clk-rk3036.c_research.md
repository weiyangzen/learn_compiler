# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3036.c

Source group: `group-001166-5801bc4ecb2f`
Grouped report: `Docs/researches/groups/group-001166-5801bc4ecb2f_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3036.c`
Purpose: RK3036 CRU clock driver. It defines the SoC PLLs, CPU clock transitions, peripheral/video/storage/audio clocks, and the single CRU provider registration path.

Important symbols/configuration:
- `rk3036_pll_rates[]` and `rk3036_cpuclk_rates[]` define available PLL/CPU operating points; CPU handling is described by `rk3036_cpuclk_data`.
- Parent maps such as `mux_busclk_p`, `mux_mmc_src_p`, `mux_i2s_pre_p`, `mux_mac_p` show a smaller, older Rockchip tree than PX30.
- `rk3036_pll_clks[]` registers `apll/dpll/gpll`, with `gpll` flagged `ROCKCHIP_PLL_SYNC_RATE`.
- `rk3036_clk_branches[]` contains both source clocks and final bus/peripheral gates.
- `rk3036_critical_clocks[]` preserves CPU/peri and DDR-related clocks.

Dependencies:
- CCF + Rockchip `"clk.h"` helper macros.
- `dt-bindings/clock/rk3036-cru.h`.
- DT compatible `"rockchip,rk3036-cru"`.

Integration role:
- `rk3036_clk_init()` performs one pre-init register write forcing `uart_pll_clk` to use GPLL, then registers PLLs, branches, armclk, soft reset, restart notifier, and the OF provider.
- This file exposes the older single-CRU model without PMU split or variant split.

Risks:
- The hardcoded `writel_relaxed(HIWORD_UPDATE(0x2, 0x3, 10), RK2928_CLKSEL_CON(13))` changes boot state before framework registration; changing/removing it can destabilize UART.
- Several bus/core divider clocks are marked read-only because CPU-rate helpers manage them; attempting to model them differently would fight the armclk code.
- Parent names like `"dummy_apll"` and multiple fractional UART/I2S/SPDIF chains mean rate propagation can be nontrivial.

Study notes:
- This file is a compact baseline for Rockchip CRU structure: PLLs, branch table, critical clocks, `CLK_OF_DECLARE`.
- Compare with `rk3128`/`rk3228` to see how the same macro vocabulary scales as SoCs add PLLs and domains.
- The timer clocks are unusual here: they mux between `xin24m` and `pclk_peri_src`, not just a fixed oscillator.
