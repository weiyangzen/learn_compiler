# Research: sources/bpf-next/drivers/clk/clk-lmk04832.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-lmk04832.c`
- Purpose: SPI/regmap driver for TI LMK04832, exposing internal VCO, SYSREF clock, paired device clocks, and per-output clocks.
- Key symbols: very large register map; `lmk04832_vco_*()` handles PLL2/VCO configuration; `lmk04832_sclk_sync_sequence()` implements the datasheet SYSREF/SYNC sequence; `lmk04832_register_clkout()` builds one DCLK per channel pair and one muxed output per channel.
- Integration: depends on an enabled `oscin` parent clock, SPI regmap, DT child nodes for per-output config (`reg`, `ti,clkout-fmt`, `ti,clkout-sysref`), and exports a onecell provider.
- Risks/study notes: many rate operations require exact divider/VCO matches and return `-EINVAL` otherwise; the driver indexes `lmk->clkout[reg]` from child `reg` without a visible bounds check; SYNC is stateful and re-run on SCLK/DCLK rate changes.
