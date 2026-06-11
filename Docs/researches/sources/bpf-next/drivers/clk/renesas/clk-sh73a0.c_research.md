# Research: sources/bpf-next/drivers/clk/renesas/clk-sh73a0.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/clk-sh73a0.c`
Purpose: SH73A0 CPG driver with multiple PLLs, div4 clocks, a special Z divider table, and DSI PHY clocks derived from register multipliers.

- Important symbols: `div4_clks[]`, `div4_div_table`, `z_div_table`; `sh73a0_cpg_register_clock()` recognizes `main`, `pll0-3`, `dsi0phy`, `dsi1phy`, `z`, and div4 outputs; init writes fixed values to SDHI clock control registers before registration.
- Dependencies: MMIO, OF, divider-table/fixed-factor CCF APIs.
- Integration role: publishes the core SH73A0 clocks with register-derived parents/multipliers so downstream devices and MSTP clocks can reference them.
- Risks: side-effectful initialization of SDHI clocks is embedded in probe/init; PLL enable interpretation is partial (`/* XXX: enable bit? */`); DSI PHY multiplier extraction is hardware-specific and opaque.
- Study notes: among the more feature-rich older Renesas root-clock drivers in this subset.
