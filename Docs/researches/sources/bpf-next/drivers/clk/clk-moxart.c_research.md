# Research: sources/bpf-next/drivers/clk/clk-moxart.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-moxart.c`
- Purpose: very small early DT clock driver for MOXA ART PLL and APB clocks, both modeled as fixed factors derived from strap/config registers.
- Key symbols: `moxart_of_pll_clk_init()` reads multiplier bits from `base + 0x30`; `moxart_of_apb_clk_init()` maps APB divider bits from `base + 0xc` through a small lookup table.
- Integration: `CLK_OF_DECLARE` only; registers each clock as a fixed-factor provider and also as a `clkdev` alias.
- Risks/study notes: `of_clk_get()` is used only as a sanity check and the handle is not otherwise used; this file is entirely read-only, with no runtime rate or gate control.
