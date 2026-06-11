# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a33.c

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a33.c`
- Purpose: CCU driver for Allwinner A33, closely related to A23 but with extra DDR/audio details and CPU PLL/mux notifiers.
- Important symbols/configuration: adds `pll_ddr1_clk`, `pll_ddr_clk` mux, `dram_clk`, `ac_dig_4x_clk`, `bus_sat_clk`, `sun8i_a33_pll_cpu_nb`, and `sun8i_a33_cpu_nb`; fixed-factor audio outputs and onecell/reset tables are adapted to shared IDs.
- Dependencies: same sunxi-ng helper family as A23, minus SDM helper include differences, plus shared header.
- Integration role: probe performs the same Audio/MIPI coercion as A23, then registers the CCU and installs notifier hooks to gate/ungate CPU PLL and reparent CPU during rate changes.
- Risks: probe mutates live PLL settings; DDR clocking is more complex due to dual DDR PLL sources; shared numbering with A23 means omissions/additions must remain ABI-compatible.
- Study notes: compare against A23 to isolate SoC deltas; the notifier setup is the main operational difference beyond the extra clocks.
