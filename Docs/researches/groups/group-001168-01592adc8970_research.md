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

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3576.c`
Purpose: RK3576 CRU driver for a newer, more heterogeneous SoC. It combines RK3588-style PLL programming, separate big/little CPU clock handling, auxiliary GRF-backed gates/muxes, and a very large multi-domain branch table spanning PMU, media, PCIe/PHY, audio, NPU, and display.

Important symbols/configuration:
- `rk3576_pll_rates[]` and `rk3576_ppll_rates[]` use `RK3588_PLL_RATE(...)`; PLL definitions use newer PLL types (`pll_rk3588_core`, `pll_rk3588`, `pll_rk3588_ddr`).
- CPU clock handling is split:
- `rk3576_cpubclk_rates[]` and `rk3576_cpubclk_data` cover big core clocking.
- `rk3576_cpulclk_rates[]` and `rk3576_cpulclk_data` cover little core clocking.
- `RK3576_BIGCORE_CLKSEL2`, `RK3576_LITCORE_CLKSEL1/2`, `RK3576_CCI_CLKSEL4`, and the `RK3576_CPUBCLK_RATE` / `RK3576_CPULCLK_RATE` macros encode divider and temporary mux sequencing, including CCI pre/post mux adjustment for little-core transitions.
- `PNAME(...)` inventory is especially broad: fixed oscillator variants, PLL/divider families, audio fractional/int parents, many mux presets for standard bus rates, SAI/SPDIF parents, GMAC/PTP refs, display pixel clocks, UART fractional parents, PMU clocks, PCIe/UFS/USB/PHY ref sources.
- `rk3576_pll_clks[]` defines `bpll/lpll/vpll/aupll/cpll/gpll/ppll`; `cpll/gpll/ppll` are marked `CLK_IGNORE_UNUSED`.
- `rk3576_clk_branches[]` includes top/bus/cci/center/ddr/gpu/npu/nvm/usb/vdec/venc/vi/vo/vpu/php/audio/sdgmac/phpphy/pmu/secure/io sections, plus GRF-backed gates/muxes such as `GATE_GRF(...)` and `MUXGRF(...)`.
- The PMU and auxiliary-phy reference logic is inline in the same branch table rather than split into a second PMU driver file.

Dependencies:
- Linux clock framework plus Rockchip helper layer.
- Syscon/regmap support via `syscon_regmap_lookup_by_compatible()` for `"rockchip,rk3576-pmu0-grf"` and `"rockchip,rk3576-ioc-grf"`.
- Auxiliary GRF bookkeeping using `struct rockchip_aux_grf`, `hash_add`, and dynamically allocated entries.
- DT bindings `dt-bindings/clock/rockchip,rk3576-cru.h`.

Integration role:
- `rk3576_clk_init()` computes max clock ID, resolves PMU0/IOC GRF regmaps, maps CRU registers, initializes provider, inserts GRF handles into `ctx->aux_grf_table`, registers PLLs, registers both `armclk_l` and `armclk_b`, registers all branches, initializes resets, restart notifier, and exports the OF provider.
- Platform/OF registration mirrors the earlier files, but this init path has extra resource setup and error unwind because GRF-backed clocks need side-channel regmaps.

Risks:
- This is the most complex file here; errors in parent arrays or register fields can affect not just internal CRU registers but external GRF-controlled routing.
- `kzalloc_obj` allocations are only partially unwound on failure; `ioc_grf_e` is never explicitly freed after success, implying intended lifetime is provider-global, but cleanup semantics depend on builtin/early-init assumptions.
- CPU clock transitions for little cores include CCI pre/post mux writes; mistakes here risk transient interconnect instability during rate changes.
- The mixture of CRU, PMU, PHP, secure, IOC, and PMU0 GRF register spaces increases copy/paste risk.
- A few clock parents reference names not defined in this snippet (`spll`, `clk_pvtm_clkout`, `aclk_secure_s`, `usbphy0_24m`, etc.); they may be supplied elsewhere, but from this file alone they are external assumptions.

Study notes:
- This file shows the upper end of Rockchip clock-driver complexity: declarative clock tables plus auxiliary regmap integration and multi-cluster CPU handling.
- Trace one GRF-backed path such as `mclk_sai*_to_io` or `clk_*_ref_src` to see how CRU clocks can depend on side registers outside the CRU MMIO block.
- Compare the CPU rate-table machinery against RK3568 to understand how newer SoCs model cluster-specific sequencing and interconnect-safe reparenting.
