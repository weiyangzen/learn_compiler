# Research: sources/bpf-next/drivers/clk/mediatek/clk-gate.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-gate.c`
Core MediaTek gate-clock implementation covering normal, inverted, no-setclr, and hardware-voter-backed gates through exported `clk_ops` tables and batch registration helpers. Important symbols are `struct mtk_clk_gate`, `mtk_clk_register_gates()`, the `mtk_clk_gate_ops_*` variants, and `mtk_clk_get_hwv_regmap()` integration; key risks are polarity mistakes, reliance on register layout metadata from SoC tables, and a visible leak path in `mtk_clk_register_gate()` when HWV ops are requested but `regmap_hwv` is missing after allocation.
