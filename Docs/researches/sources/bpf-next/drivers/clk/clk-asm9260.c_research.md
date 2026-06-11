# Research: sources/bpf-next/drivers/clk/clk-asm9260.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/clk-asm9260.c`
- Purpose: early OF clock-controller setup for the Alphascale ASM9260, registering PLL, muxes, gates, and dividers from a single MMIO block.
- Important symbols/configuration: large register-offset list, descriptor tables `asm9260_div_clks`, `asm9260_mux_gates`, `asm9260_ahb_gates`, mux parent-data arrays and `three_mux_table`, and `asm9260_acc_init()` via `CLK_OF_DECLARE`.
- Dependencies: CCF OF registration helpers, direct MMIO mapping, DT binding IDs from `alphascale,asm9260.h`.
- Integration role: creates a fixed-rate PLL clock from `HW_SYSPLLCTRL`, muxes for main/UART/I2S/WDT/CLKOUT paths, UEN-backed gates, numerous dividers, then AHB peripheral gates, and publishes a onecell provider.
- Risks: error path only unmaps base after partial registration; several mux-gate descriptors have `idx = 0` because they are not inserted into `clk_data`, so they exist only by name; one divider entry uses `"i2s0_gate"` as parent for `i2s1s_div`, which may be intentional or may deserve scrutiny.
- Study notes: this file is more table-driven than algorithmic. Distinguish three registration categories: internal helper clocks not exported in `clk_data`, exported divider clocks, and exported AHB gates.
