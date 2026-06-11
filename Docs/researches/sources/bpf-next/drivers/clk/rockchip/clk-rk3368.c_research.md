# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3368.c

Source group: `group-001167-946c742edc46`
Grouped report: `Docs/researches/groups/group-001167-946c742edc46_research.md`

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
