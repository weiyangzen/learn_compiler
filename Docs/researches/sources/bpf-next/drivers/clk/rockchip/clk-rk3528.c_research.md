# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3528.c

Source group: `group-001167-946c742edc46`
Grouped report: `Docs/researches/groups/group-001167-946c742edc46_research.md`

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
