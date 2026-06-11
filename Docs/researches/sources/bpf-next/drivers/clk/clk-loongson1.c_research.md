# Research: sources/bpf-next/drivers/clk/clk-loongson1.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-loongson1.c`
- Purpose: early DT clock setup for Loongson-1 LS1B/LS1C using statically declared PLL/divider/fixed-factor clocks.
- Key symbols: macro-generated `ls1b_*` / `ls1c_*` clock objects; `ls1x_pll_recalc_rate()` interprets fixed/int/frac PLL fields; `ls1x_divider_set_rate()` toggles a bypass bit around divider writes.
- Integration: `CLK_OF_DECLARE` init maps the register block once, patches each `ls1x_clk.reg`, registers the hardware clocks, then adds a onecell provider.
- Risks/study notes: `ls1x_pll_rate_part()` uses `GENMASK(shift + width, shift)`, which looks one bit wider than the common `width - 1` pattern and deserves verification; divider programming has no hardware-ready polling.
