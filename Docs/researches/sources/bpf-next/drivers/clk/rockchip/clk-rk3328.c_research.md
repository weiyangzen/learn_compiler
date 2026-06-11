# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3328.c

Source group: `group-001167-946c742edc46`
Grouped report: `Docs/researches/groups/group-001167-946c742edc46_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3328.c`
Purpose: declarative RK3328 CRU clock tree description plus early init hook. It defines PLLs, CPU clock rate transitions, branch/mux/divider/gate topology, MMC phase clocks, and restart/reset wiring for the SoC.

Important symbols/configuration:
- `rk3328_pll_rates` and `rk3328_pll_frac_rates` encode supported integer/fractional PLL outputs for `apll/dpll/cpll/gpll/npll`.
- `rk3328_cpuclk_rates` and `rk3328_cpuclk_data` describe safe divider settings when `armclk` changes rate.
- `rk3328_clk_branches[]` is the main topology table, covering core, DDR, bus, audio, UART, VIO, PERI, GMAC, MMC, and video clocks.
- GRF-backed muxes (`MUXGRF`) and secure gates (`SGRF_GATE`) show that some clock control is outside the CRU register block.
- `rk3328_critical_clocks[]` is a manually curated keep-alive list for bus/DDR/debug/PMU/NIU paths.

Dependencies/integration:
- Depends on the common Rockchip clock framework in `clk.h`, Linux CCF headers, OF mapping via `of_iomap`, and `dt-bindings/clock/rk3328-cru.h` IDs.
- Integrated through `CLK_OF_DECLARE("rockchip,rk3328-cru", rk3328_clk_init)`, so init is device-tree driven during early boot.
- `rk3328_clk_init()` computes max clock ID from the branch table, registers PLLs/branches/ARM clock, installs soft-reset and restart support, then exposes the provider.

Risks:
- The file is table-heavy and string-linked; parent-name or bitfield mistakes are easy to make and hard to detect.
- Several paths depend on external GRF state (`MUXGRF`, watchdog via `SGRF_GATE`, MAC clock routing), so behavior is not fully local to this file.
- Critical clock protection is manual; omissions can cause boot/runtime hangs, while over-protection can hide unused-clock issues.
- Dummy parents such as `dummy_hdmiphy` indicate placeholders that must match broader board/display bring-up.

Study notes:
- Read this as a data model, not procedural logic: most semantics come from `PLL`, `COMPOSITE`, `GATE`, `MMC`, and `MUXGRF` macros from `clk.h`.
- The init path is short; the real content is the branch table and CPU/PLL rate tables.
- Good anchor points for studying are `rk3328_cpuclk_rates`, the GMAC block, and the `rk3328_critical_clocks` list.
