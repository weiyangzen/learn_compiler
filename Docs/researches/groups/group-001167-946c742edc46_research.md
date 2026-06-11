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

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3368.c`
Purpose: RK3368 CRU description for a dual-cluster CPU design, with separate clock programming for big/little clusters, plus the broader peripheral/video/audio clock tree.

Important symbols/configuration:
- `rk3368_pll_rates` provides integer PLL operating points for `apllb/aplll/dpll/cpll/gpll/npll`.
- `rk3368_cpuclkb_data`/`rk3368_cpuclkb_rates` and `rk3368_cpuclkl_data`/`rk3368_cpuclkl_rates` separately model cluster B and cluster L transitions.
- `div_ddrphy_t` is a custom divider lookup for DDR PHY source selection.
- `rk3368_clk_branches[]` defines most clocks, including audio fracmuxes, display/video clocks, GPU, MMC, GMAC, HSIC, and many bus/peripheral gates.
- Comments explicitly document cases where hardware GRF/SGRF state affects clock meaning, especially video path selection and watchdog/timer gating.

Dependencies/integration:
- Uses Linux CCF/OF infrastructure plus Rockchip helpers from `clk.h` and numeric IDs from `dt-bindings/clock/rk3368-cru.h`.
- Registered via `CLK_OF_DECLARE("rockchip,rk3368-cru", rk3368_clk_init)`.
- `rk3368_clk_init()` mirrors the standard Rockchip pattern: map registers, size the clock namespace from the branch table, register PLLs/branches, protect critical clocks, register both ARM cluster clocks, then install reset/restart support.

Risks:
- Cluster-specific divider tables mean CPU rate changes are more fragile than in single-cluster parts.
- Several comments admit the software view is simplified versus hardware muxing, especially where GRF bits select between alternative upstream paths.
- The file mixes read-only derived dividers with programmable roots; incorrect assumptions about which fields are software-owned could break rate changes.
- Critical-clock coverage is manual and relatively small; it assumes other always-on requirements are handled elsewhere.

Study notes:
- The big/little split is the main structural feature; compare `RK3368_CPUCLKB_RATE` and `RK3368_CPUCLKL_RATE`.
- Many clocks are represented as “pre” roots plus gated consumers; trace those names before reading leaf gates.
- The inline comments around video, MCU, and PMU clocks are important because they describe hardware behavior not obvious from macro calls alone.

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3399.c`
Purpose: combined RK3399 main-CRU and PMU-CRU clock driver. It models the large SoC clock tree, dual CPU clusters, a separate PMU clock domain, and their init/probe glue.

Important symbols/configuration:
- `rk3399_pll_rates` is the shared PLL rate table; `rk3399_pll_clks[]` covers `lpll/bpll/dpll/cpll/gpll/npll/vpll`, while `rk3399_pmu_pll_clks[]` adds PMU-domain `ppll`.
- `rk3399_cpuclkl_*` and `rk3399_cpuclkb_*` define safe rate/divider programming for little and big clusters.
- `rk3399_clk_branches[]` is the main CRU topology; `rk3399_clk_pmu_branches[]` is the PMU-specific topology.
- Separate critical clock arrays (`rk3399_cru_critical_clocks`, `rk3399_pmucru_critical_clocks`) protect always-on paths in each domain.
- Special branch types stand out: `COMPOSITE_DDRCLK(... ROCKCHIP_DDRCLK_SIP)`, `COMPOSITE_FRACMUX_NOGATE`, and many `*_NOC`/performance-monitor gates.

Dependencies/integration:
- Depends on the Rockchip CCF helpers in `clk.h`, Linux OF/platform/regmap/property APIs, and `dt-bindings/clock/rk3399-cru.h`.
- The file exposes both `CLK_OF_DECLARE` hooks for `rockchip,rk3399-cru` / `rockchip,rk3399-pmucru` and a built-in platform driver with `of_match_table` dispatching to the same init routines.
- `rk3399_clk_init()` and `rk3399_pmu_clk_init()` each map a register block, register PLLs/branches, protect critical clocks, install resets, and publish the provider.

Risks:
- This file spans two register domains and two init paths, so naming or ownership mistakes can cross domains silently.
- Some definitions visibly share bits or repeat entries, for example duplicate names in critical-clock arrays; that suggests manual maintenance overhead.
- Many clocks rely on external hardware conventions documented only in comments, such as CIF/ISP mux behavior and GRF-controlled signal selection.
- The tree is deep and reused heavily; parent-rate propagation flags (`CLK_SET_RATE_PARENT`, `CLK_SET_RATE_NO_REPARENT`) matter a lot for display/audio correctness.

Study notes:
- Study the file in layers: PLLs, CPU clusters, main CRU branches, PMU branches, then the probe/registration glue.
- The PMU section is not just a subset; it owns independent timers, UART4, CM0S, GPIO, and 32k infrastructure.
- The presence of both `CLK_OF_DECLARE` and a built-in platform driver is a notable integration detail worth validating against the wider Rockchip clock subsystem.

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

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3528.c`
Purpose: RK3528 CRU platform driver with optional auxiliary GRF-backed clock registration for VO/VPU MMC phase clocks. It defines the main CRU tree, CPU clocking, DDR/GPU/video/peripheral domains, and conditionally extends the provider when VO/VPU syscon GRFs exist.

Important symbols/configuration:
- `rk3528_pll_rates` and `rk3528_pll_clks[]` cover `apll/cpll/gpll/ppll/dpll`, with `ppll` fixed-mode and `dpll` living in DDR PHY space.
- `rk3528_cpuclk_rates` plus `rk3528_cpuclk_data` describe ARM clock transitions between `apll` and `gpll`.
- The file defines many fractional audio/UART paths via dedicated fracmux branch objects before the main table.
- `rk3528_clk_branches[]` is the main CRU tree; `rk3528_vo_clk_branches[]` and `rk3528_vpu_clk_branches[]` add MMC sample/drive clocks via `MMC_GRF`.
- Probe logic dynamically increases `nr_clks` if VO or VPU GRFs are found, then stores those GRFs in `ctx->aux_grf_table` keyed by `grf_type_vo` / `grf_type_vpu`.

Dependencies/integration:
- Depends on Linux platform/devm/syscon/regmap/minmax/slab helpers, the Rockchip clock core in `clk.h`, and `dt-bindings/clock/rockchip,rk3528-cru.h`.
- Integrated through a built-in platform driver with `of_match_table = "rockchip,rk3528-cru"`.
- `clk_rk3528_probe()` is more dynamic than older files: it maps the CRU resource, optionally discovers VO/VPU GRFs, registers main PLLs/ARM clock/branches, conditionally registers auxiliary branch sets, then installs reset/restart support and exports the provider.

Risks:
- MMC phase clocks are only registered when the corresponding VO/VPU GRF syscon is present; missing compatible syscons silently shrink the available clock set.
- This file relies heavily on `CLK_IS_CRITICAL` at definition sites; the always-on set is dispersed rather than centralized.
- Main CRU and auxiliary GRF clocks share one provider namespace, so ID collisions or incorrect `nr_clks` sizing would be serious.
- The optional GRF path allocates and hashes `rockchip_aux_grf` entries at probe time; partial registration paths need careful review when modifying init flow.

Study notes:
- The optional VO/VPU GRF registration is the main architectural difference from the other files here.
- Read the probe first, then the three branch arrays, because the registration order explains why MMC phase clocks are split out.
- The clock tree mixes classic bus/peripheral roots with newer media blocks (`rkvdec`, `rkvenc`, `vdpp`, `hdcp`, PCIe/GMAC domains), so domain grouping in the table is useful for navigation.
