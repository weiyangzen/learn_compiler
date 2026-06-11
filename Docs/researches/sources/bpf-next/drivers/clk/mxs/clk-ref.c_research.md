# Research: sources/bpf-next/drivers/clk/mxs/clk-ref.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/mxs/clk-ref.c`
- Purpose: PLL-derived reference clocks sharing a packed register format with gate and fractional divisor per lane.
- Important symbols: `struct clk_ref`, `clk_ref_enable()/disable()`, rate formula in `clk_ref_recalc_rate()`, `mxs_clk_ref()`.
- Dependencies: `mxs_lock`, MMIO packed fields, generic CCF rate negotiation.
- Integration role: provides intermediate `"ref_*"` clocks (`ref_cpu`, `ref_emi`, etc.) that feed later mux/divider stages.
- Risks: assumes divisor range 18..35 and no zero handling in recalc; if hardware contains an unexpected smaller value, division by zero/garbage is possible.
- Study notes: divisor encoding is inverse-style: output = parent * 18 / frac; higher `frac` lowers rate.
