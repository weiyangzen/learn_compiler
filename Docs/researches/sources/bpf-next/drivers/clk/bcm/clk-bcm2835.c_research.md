# Research: sources/bpf-next/drivers/clk/bcm/clk-bcm2835.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-bcm2835.c`
Purpose: main CPRMAN driver for BCM2835/BCM2711, modeling PLLs, PLL channels, mux/divider clocks, gates, measurement/debug helpers, and SoC differences. Important symbols: `bcm2835_cprman`, descriptor types `bcm2835_pll_data`, `bcm2835_pll_divider_data`, `bcm2835_clock_data`, `bcm2835_gate_data`, the large `clk_desc_array`, and core ops such as `bcm2835_pll_*`, `bcm2835_clock_*`, `bcm2835_register_*`. Dependencies: DT parent names (`xosc`, DSI PHY clocks), MMIO passworded writes, common clock framework, debugfs, and DT binding IDs from `bcm2835.h`. Integration/risk/study notes: this file is the central clock-tree implementation rather than a thin wrapper; notable subtleties include BCM2711-specific PLL feedback behavior, preference against PLLC parents unless already selected, fractional divider math, permanent prepare-enable of the SDRAM parent, and many critical clocks that firmware or always-on subsystems depend on.
