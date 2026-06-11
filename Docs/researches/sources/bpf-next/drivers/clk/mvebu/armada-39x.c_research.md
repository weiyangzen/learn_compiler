# Research: sources/bpf-next/drivers/clk/mvebu/armada-39x.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/armada-39x.c`
- Purpose: Armada 39x core-clock and gating-clock setup, including a reference clock output derived from SAR high bits.
- Important symbols: split low/high SAR register parsing, `armada_39x_refclk_ratio()`, fixed ratio outputs for `nbclk`, `hclk`, and `dclk`.
- Dependencies/integration: uses `mvebu_coreclk_setup()` with `get_refclk_freq`, plus standard gating provider setup.
- Risks/study notes: unlike earlier SoCs, the ratio outputs are fixed constants rather than table-based; unsupported CPU selections return zero.
