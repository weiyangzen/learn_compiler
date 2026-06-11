# Research: sources/bpf-next/drivers/clk/at91/dt-compat.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/dt-compat.c`
Purpose: Device-tree compatibility layer that instantiates individual AT91 clock nodes instead of a monolithic SoC PMC setup. Important symbols are the many `CLK_OF_DECLARE` setup functions, `dt_pcr_layout`, the parsers `of_at91_get_clk_range()`, `of_at91_clk_master_get_characteristics()`, and `of_at91_clk_pll_get_characteristics()`. Dependencies are extensive: all registration helpers from `pmc.h`, `syscon`/`regmap`, feature Kconfig guards, and DT properties such as `clock-output-names`, `atmel,clk-output-range`, and `atmel,pll-clk-output-ranges`. Integration role is to translate DT-described clock topology into registered `clk_hw` objects and per-node providers for older bindings. Risks/study notes: many failures are silent `continue`/`return`, so malformed DT can drop clocks without strong diagnostics, and several child loops read `clock-output-names` from the parent node rather than the child, which makes naming behavior easy to misconfigure.
