# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3576.c

Source group: `group-001168-01592adc8970`
Grouped report: `Docs/researches/groups/group-001168-01592adc8970_research.md`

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
