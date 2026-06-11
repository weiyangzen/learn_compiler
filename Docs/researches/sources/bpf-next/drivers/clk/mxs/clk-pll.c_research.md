# Research: sources/bpf-next/drivers/clk/mxs/clk-pll.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/mxs/clk-pll.c`
- Purpose: fixed-rate PLL clock wrapper with explicit power and gate control bits.
- Important symbols: `struct clk_pll`, `clk_pll_prepare()/unprepare()`, `clk_pll_enable()/disable()`, `clk_pll_recalc_rate()`, `mxs_clk_pll()`.
- Dependencies: MMIO `SET`/`CLR` register convention, 10 µs settle delay on power-up, CCF registration.
- Integration role: forms the root programmable-but-rate-fixed PLL nodes used by the MXS SoC clock trees.
- Risks: no lock polling beyond fixed `udelay(10)`; rate is static constructor data, so hardware retuning outside the driver is invisible.
- Study notes: power control and output gate are separate; `.prepare` powers the PLL, `.enable` ungates bit 31.
