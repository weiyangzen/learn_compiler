# Research: sources/bpf-next/drivers/clk/pistachio/clk-pll.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/pistachio/clk-pll.c`
- Purpose: Pistachio PLL engine implementing two GF40LP PLL variants: fractional and LA integer.
- Important symbols: register field macros, operating bounds (`MIN_PFD`, `MIN_VCO_*`, `MAX_OUTPUT_*`), `struct pistachio_clk_pll`, mode helpers, `pll_get_params()`, variant-specific ops and `pll_register()`.
- Dependencies: MMIO access, rate tables supplied by topology code, generic CCF ops, 64-bit division helpers.
- Integration role: registers PLL clocks for the Pistachio providers; can operate fixed-rate if no rate table is supplied or programmable if a table exists.
- Risks: set-rate path only accepts exact matches from supplied rate tables, so runtime programmability is table-bounded. Warnings are emitted for out-of-range VCO/PFD/postdiv conditions, but programming may still proceed. Lock wait is unbounded busy-poll in `pll_lock()`.
- Study notes: fractional PLLs can switch between integer and fractional mode by toggling DSMPD/DACPD, while LA integer PLLs use a different register packing for postdivs.
