# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3506.c

Source group: `group-001167-946c742edc46`
Grouped report: `Docs/researches/groups/group-001167-946c742edc46_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3506.c`
Purpose: RK3506 CRU driver with a very matrix-heavy audio/peripheral topology, three fractional PLLs, a multi-parent CPU clock, and explicit PMU clock definitions mixed into the same file.

Important symbols/configuration:
- `rk3506_pll_rates` documents supported frac-PLL constraints and rate table entries for `gpll/v0pll/v1pll`.
- `rk3506_cpuclk_rates` plus `rk3506_armclk` drive CPU rate switching; this file uses `rockchip_clk_register_armclk_multi_pll()` rather than the simpler single-structure armclk registration.
- Parent arrays are extensive and audio-centric: UART/common/voice frac matrices, SAI/ASRC/PDM/SPDIF routing, timer alternate sources, and PMU clock muxes.
- `rk3506_clk_branches[]` contains both normal CRU and PMU register-space clocks, using `RK3506_*` and `RK3506_PMU_*` macros in one table.
- `PVTPLL_SRC_SEL_PVTPLL` and the final `writel_relaxed(... RK3506_CLKSEL_CON(15))` explicitly force the CPU PVTPLL source after registration.

Dependencies/integration:
- Uses Linux CCF, OF/platform support, `dt-bindings/clock/rockchip,rk3506-cru.h`, and Rockchip helpers from `clk.h`.
- Registered both through `CLK_OF_DECLARE("rockchip,rk3506-cru", rk3506_clk_init)` and a built-in platform driver calling the same init function.
- `rk3506_clk_init()` sizes the namespace from the branch table, maps registers, registers PLLs, registers the multi-PLL arm clock, registers branches, calls `rk3506_rst_init()`, installs restart support, publishes the provider, then programs the PVTPLL source.

Risks:
- The clock tree is highly string-coupled and parent-rich; this raises the chance of mismatched producer/consumer names. One visible example to double-check is `clk_pmu_hp_timer_parents_p`, which references `gpll_div_100m` while the visible producer is named `clk_gpll_div_100m`.
- Mixing CRU and PMU clocks in one branch table makes register-space ownership easy to misread.
- The manual post-init `writel_relaxed()` overrides a specific selector outside the generic framework path; future refactors must preserve that side effect.
- Many parents are external or dummy (`clk_core_pvtpll`, `dummy_vop_dclk`, SAI inputs), so full behavior depends on broader board/audio/display integration.

Study notes:
- This file is more “clock fabric” than simple peripheral gating; the frac-matrix and ASRC routing tables are central.
- Unlike older files that rely on a separate critical-clock array, many branches here are marked directly with `CLK_IS_CRITICAL`.
- The most distinctive implementation detail is the explicit PVTPLL handling around `armclk`.
