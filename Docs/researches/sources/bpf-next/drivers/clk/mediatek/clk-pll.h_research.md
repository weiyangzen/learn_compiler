# Research: sources/bpf-next/drivers/clk/mediatek/clk-pll.h

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-pll.h`
- Purpose: MediaTek PLL descriptor and object definitions.
- Important symbols: `struct mtk_pll_data` describes register offsets, bit fields, limits, flags, optional custom ops, and parent; `struct mtk_clk_pll` stores resolved MMIO pointers and runtime state; flags include `HAVE_RST_BAR`, `PLL_AO`, `PLL_PARENT_EN`.
- Dependencies: Linux CCF types and MMIO pointer types.
- Integration role: SoC drivers fill `mtk_pll_data` tables; `clk-pll.c` consumes them to create CCF PLLs.
- Risks: many fields are optional with fallback behavior (`en_reg`, `pcw_chg_reg`, default `pll_en_bit`, default integer bits), so partial descriptors can still register but behave differently than intended.
- Study notes: this header is the contract for all MediaTek PLL table files; pair it with `mtk_clk_register_pll_ops()` to see how each field is interpreted.
