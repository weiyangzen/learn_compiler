# Research: sources/bpf-next/drivers/clk/clk-loongson2.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-loongson2.c`
- Purpose: table-driven platform clock driver for multiple Loongson-2 families, mixing custom PLL/scale clocks with generic divider/gate/fixed helpers.
- Key symbols: `loongson2_clk_board_info` arrays define each SoC tree; custom recalc ops are `loongson2_pll_recalc_rate()` and `loongson2_freqscale_recalc_rate()`; `loongson2_clk_probe()` materializes the table into `clk_hw_onecell_data`.
- Integration: platform-driver only, using `readq()` MMIO, devm clock registration, OF match data, and parent refclk from DT.
- Risks/study notes: probe iterates `data[i]` up to `clks_num`, so it assumes the board-info table is dense and ordered by `id`; that matches the visible tables but is a structural assumption.
