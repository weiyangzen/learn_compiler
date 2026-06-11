# Research: sources/bpf-next/drivers/clk/rockchip/clk-rv1126.c

Source group: `group-001169-760bb3e7779c`
Grouped report: `Docs/researches/groups/group-001169-760bb3e7779c_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rv1126.c`

- Purpose: RV1126 clock driver split across two compatible blocks: PMUCRU and main CRU. It defines separate PLL sets, the CPU clock, many bus/audio/video/storage/USB/GMAC clocks, reset/restart support, and critical-clock protection.
- Important symbols/configuration: `rv1126_pmu_pll_clks` vs `rv1126_pll_clks` separate PMU and main PLL domains; `rv1126_cpuclk_rates`/`rv1126_cpuclk_data` describe single-core ARM rate switching; numerous fracmux helpers (`rv1126_uart*`, `rv1126_i2s*`, `rv1126_audpwm_fracmux`, `rv1126_dclk_vop_fracmux`) provide audio/UART/display fractional outputs; GMAC handling is notable for `MUXGRF`, `MUXTBL`, factor clocks, and explicit GRF register use via `RV1126_GMAC_CON` and `RV1126_GRF_IOFUNC_CON1`.
- Dependencies: common clock framework, platform bus support, DT IDs from `rockchip,rv1126-cru.h`, Rockchip helpers from `clk.h`, plus GRF-backed mux support (`grf_type_sys`) and reset/restart helpers. This file depends on platform-driver matching rather than pure `CLK_OF_DECLARE`.
- Integration role: `rv1126_pmu_clk_init()` and `rv1126_clk_init()` are selected through `clk_rv1126_match_table` data pointers. `clk_rv1126_probe()` dispatches to the right init for `"rockchip,rv1126-cru"` or `"rockchip,rv1126-pmucru"`. Each init maps registers, registers PLLs/branches, exposes an OF provider, and the main CRU also registers armclk, soft resets, restart notifier, and critical clocks.
- Risks: the dual-provider design means consumers must bind against the correct compatible and clock namespace; PMU and main CRU clocks are initialized independently. GMAC clocks are especially fragile because they mix ordinary CRU muxes with GRF-controlled muxing and hardcoded mux index remapping (`rgmii_mux_idx`).
- Study notes: this file is useful for studying a two-CRU Rockchip design and the boundary between always-on PMU clocks and main-domain clocks. The critical clock list is also informative: it highlights the clocks the author considered unsafe to gate, including DDR, bus, USB host UTMI, and several NIU-related clocks.
