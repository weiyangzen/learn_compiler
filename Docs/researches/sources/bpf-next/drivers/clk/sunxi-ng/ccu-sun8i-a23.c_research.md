# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a23.c

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a23.c`
- Purpose: CCU driver for Allwinner A23, defining its PLLs, bus gates, module clocks, resets, and probe-time PLL fixups.
- Important symbols/configuration: `pll_cpux_clk` as explicit `struct ccu_nkmp`, audio SDM table, hardwired `pll_mipi_clk`, bus gates named `bus_*`, and `sun8i_a23_hw_clks`/`sun8i_a23_ccu_resets`.
- Dependencies: sunxi-ng CCU helpers across divider/gate/mux/phase/SDM layers and the shared A23/A33 header.
- Integration role: `sun8i_a23_ccu_probe()` maps registers, forces Audio-1x divider and MIPI mode, then registers the descriptor via `devm_sunxi_ccu_probe()` for compatible `allwinner,sun8i-a23-ccu`.
- Risks: comments note unknown USB parentage and unsupported HDMI-mode MIPI behavior; audio naming mismatch from forced divider still applies; no notifier protection around CPU PLL changes here, unlike some later SoCs.
- Study notes: relative to A33, this file is the simpler baseline; many clocks are built with macros, while a few custom structs reveal where hardware encoding needed manual description.
