# Research: sources/bpf-next/drivers/clk/mxs/clk-frac.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/mxs/clk-frac.c`
- Purpose: implements an adjustable fractional divider clock with a hardware busy bit.
- Important symbols: `struct clk_frac`, `clk_frac_recalc_rate()`, `clk_frac_determine_rate()`, `clk_frac_set_rate()`, `mxs_clk_frac()`.
- Dependencies: raw MMIO access, `mxs_lock`, `mxs_clk_wait()`, 64-bit division helpers (`do_div`).
- Integration role: used for SAIF clocks on i.MX23/i.MX28 where output is `parent * div / 2^width`.
- Risks: width-based masks use `(1 << width)` and assume width is small enough for `u32`; rounding in `determine_rate()` is manual and may not exactly mirror hardware truncation for all edge cases.
- Study notes: unlike a conventional divider, bigger field values increase output rate; zero divisor is explicitly rejected.
