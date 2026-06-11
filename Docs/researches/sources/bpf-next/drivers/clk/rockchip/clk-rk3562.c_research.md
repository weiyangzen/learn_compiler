# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3562.c

Source group: `group-001168-01592adc8970`
Grouped report: `Docs/researches/groups/group-001168-01592adc8970_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3562.c`
Purpose: RK3562 CRU clock driver that declares PLLs, parent-name mux tables, hundreds of branch clocks, reset hookup, restart notifier hookup, and OF/platform registration for `"rockchip,rk3562-cru"`.

Important symbols/configuration:
- `rk3562_pll_rates[]` is the supported PLL frequency table for most PLLs; `dpll` explicitly has `NULL` rates and is marked `CLK_IS_CRITICAL`.
- `rk3562_pll_clks[]` defines six PLLs (`apll/gpll/vpll/hpll/cpll/dpll`) using `PLL(...)`; several permit power-down via `ROCKCHIP_PLL_ALLOW_POWER_DOWN`.
- `PNAME(...)` arrays encode parent topology for shared mux inputs, especially audio, UART, matrix, PHY-ref, and display/camera paths.
- `rk3562_clk_sai*_fracmux`, `rk3562_clk_spdif_fracmux`, `rk3562_clk_uart*_fracmux`, `rk3562_rtc32k_pmu_fracmux`, `rk3562_clk_pmu1_uart0_fracmux` are dedicated post-fraction mux branches used by `COMPOSITE_FRACMUX(...)`.
- `rk3562_clk_branches[]` is the main SoC clock tree split by power/clock domains (`PD_TOP`, `PD_BUS`, `PD_CORE`, `PD_DDR`, `PD_GPU`, `PD_NPU`, `PD_PERI`, `PD_PHP`, `PD_PMU0/1`, media domains). It uses Rockchip clock macros such as `COMPOSITE`, `COMPOSITE_NODIV`, `COMPOSITE_NOMUX`, `GATE`, `MMC`, `FACTOR`, `FACTOR_GATE`.
- `MFLAGS`, `DFLAGS`, `GFLAGS` standardize hiword write semantics and gate-disable behavior.

Dependencies:
- Linux common clock framework and Rockchip helper layer from `clk.h`.
- DT clock IDs from `dt-bindings/clock/rockchip,rk3562-cru.h`.
- OF mapping via `of_iomap`, restart/reset helpers via `rockchip_register_restart_notifier()` and `rk3562_rst_init()`.

Integration role:
- `rk3562_clk_init()` computes max clock ID from the branch table, maps CRU registers, initializes a `rockchip_clk_provider`, registers PLLs and branch clocks, installs reset/restart support, and publishes the provider with `rockchip_clk_of_add_provider`.
- Dual registration style is visible: `CLK_OF_DECLARE(...)` for early OF init and a builtin platform driver for matched platform probing.

Risks:
- This file is table-heavy; wrong register offsets, bit positions, or parent ordering would silently misclock peripherals.
- Several clocks are marked `CLK_IS_CRITICAL`/`CLK_IGNORE_UNUSED`; changes here can affect boot stability and power behavior.
- Fractional UART/audio paths depend on matching `*_fracmux` wiring; incorrect parent ordering could break rate propagation.
- There is at least one cross-family-looking reference (`RK3328_CLKGATE_CON(1)` in DDR factor gate), worth checking when auditing for copy/paste errors.

Study notes:
- The main learning value is how Rockchip CRU drivers encode entire clock trees declaratively through macro tables rather than imperative logic.
- Follow one subsystem end-to-end, such as UART or SAI, to understand the pattern: source composite -> fracmux -> final gate/output.
- Compare `rk3562_clk_init()` with later SoCs here to see how auxiliary GRF handling and CPU clock registration evolve.
