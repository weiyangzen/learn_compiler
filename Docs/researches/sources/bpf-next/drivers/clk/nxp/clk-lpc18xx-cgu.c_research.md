# Research: sources/bpf-next/drivers/clk/nxp/clk-lpc18xx-cgu.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/nxp/clk-lpc18xx-cgu.c`
- Purpose: source/base clock generation driver for LPC18xx/LPC43xx CGU, covering source muxes, PLLs, integer dividers A-E, and base clocks.
- Important symbols: source/base name tables, source-selection tables, `lpc18xx_cgu_src_clk_divs[]`, `lpc18xx_cgu_base_clks[]`, PLL helpers for PLL0/PLL1, and the registration helpers for div/base/pll clocks.
- Dependencies: DT binding enums from `lpc18xx-cgu.h`, composite CCF APIs, OF parent name retrieval for the external oscillator.
- Integration role: establishes named source clocks (`irc`, `osc`, `pll*`, `idiv*`) and publishes base clocks through an OF onecell provider; CCU later consumes those base clock names.
- Risks: PLL0 support is restricted to post/pre dividers of 1 and warns otherwise; `determine_rate`/`set_rate` use manual formulas and limited retry loops, so unsupported configurations fail noisily. Arrays reserve slots for missing sources/bases using zeroed structs, so registration must tolerate holes.
- Study notes: this file models two layers: raw source clocks and consumer-facing base clocks. SAFE clock is mux-only and intentionally ungated.
