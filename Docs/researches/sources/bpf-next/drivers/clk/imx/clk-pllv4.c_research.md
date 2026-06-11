# Research: sources/bpf-next/drivers/clk/imx/clk-pllv4.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-pllv4.c`
- Purpose: PLLv4 helper for newer fractional PLLs, including i.MX8ULP-specific register layout and optional multiplier-range mode.
- Important symbols: `clk_pllv4`, valid multiplier table/range, `clk_pllv4_determine_rate()`, `clk_pllv4_set_rate()`, constructor `imx_clk_hw_pllv4()`.
- Dependencies: `clk.h`, polling on `PLL_VLD`, subtype-dependent register offsets (`IMX8ULP_PLL_*_OFFSET`).
- Integration role: backend used by i.MX8ULP CGC clock driver for SPLL/PLL4 programming.
- Risks/study notes: determine/set logic rejects cases where numerator would be `>= denominator`, falling back to integer-only rounding; `use_mult_range` changes validation semantics from discrete table to continuous range.
