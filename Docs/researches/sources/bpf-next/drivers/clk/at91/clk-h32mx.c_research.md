# Research: sources/bpf-next/drivers/clk/at91/clk-h32mx.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-h32mx.c`
Purpose: Small divider clock for the SAMA5D4 H32MX domain, selecting either `parent` or `parent / 2`. Important symbols are `H32MX_MAX_FREQ`, `clk_sama5d4_h32mx_recalc_rate()`, `clk_sama5d4_h32mx_determine_rate()`, and `clk_sama5d4_h32mx_set_rate()`, all operating on `AT91_PMC_MCKR.AT91_PMC_H32MXDIV`. Dependencies are minimal: `regmap`, common clock registration, and PMC register definitions. Integration role is to sit between master clock and a subset of 32-bit peripheral clocks on SAMA5D2-era designs. Risks/study notes: only two output rates are representable, and the implementation warns on over-fast input but does not actively prevent it unless callers choose the halved rate.
