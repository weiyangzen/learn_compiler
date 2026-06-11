# Research: sources/bpf-next/drivers/clk/renesas/r7s9210-cpg-mssr.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/r7s9210-cpg-mssr.c`
Purpose: R7S9210 CPG/MSSR description file defining early clocks, core clocks, module clocks, and a custom register callback for RZ/A2-style hardware.

- Important symbols: `r7s9210_early_core_clks`, `r7s9210_core_clks`, `r7s9210_mod_clks`; `ratio_tab[]` plus `r7s9210_update_clk_table()` rewrite divider values based on `FRQCR` and external clock rate; `rza2_cpg_clk_register()` implements custom `.main` and `.pll`.
- Dependencies: Renesas CPG/MSSR framework (`renesas-cpg-mssr.h`), DT clock IDs, MMIO read of `CPG_FRQCR`.
- Integration role: data-driven frontend consumed by the generic CPG/MSSR core; early init uses `cpg_mssr_early_init()`.
- Risks: illegal `FRQCR` values trigger `BUG_ON(1)`; divider tables are mutated globally at init based on runtime state; `cpg_mode` is inferred partly from `extal` rate, coupling board input frequency to mode logic.
- Study notes: demonstrates how Renesas newer families moved from hand-written clock registration to declarative CPG/MSSR descriptors plus callback hooks.
