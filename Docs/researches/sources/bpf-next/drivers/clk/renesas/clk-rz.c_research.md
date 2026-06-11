# Research: sources/bpf-next/drivers/clk/renesas/clk-rz.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/clk-rz.c`
Purpose: RZ/A1 CPG driver registering PLL and a small number of derived clocks, with mode-pin reads done through direct physical ioremap.

- Important symbols: `rz_cpg_read_mode_pins()` maps `PPR0`/`PIBC0` directly to read a mode strap; `rz_cpg_register_clock()` supports `pll`, `i`, and `g`.
- Dependencies: direct physical MMIO, OF clock provider API, fixed-factor clocks, Renesas MSTP clock-domain helper.
- Integration role: very early root-clock provider for the RZ/A1 family; later module clocks are attached via `cpg_mstp_add_clk_domain(np)`.
- Risks: hard-coded physical addresses and `BUG_ON` on ioremap failure; comment admits `i` and `g` are approximated as fixed current-speed clocks rather than fully modeled variable clocks.
- Study notes: explicitly a bring-up-oriented simplification, not a full-featured dynamic clock driver.
