# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2701-aud.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-aud.c`
MT2701 audio-subsystem provider: four register banks (`audio0..3_cg_regs`) and a large `audio_clks[]` table mixing real gates with many `GATE_DUMMY()` placeholders. It integrates through `mtk_clk_simple_probe()` plus `devm_of_platform_populate()` for child devices, and the main study point is that parent names such as `aud_mux1_sel`, `asm_h_sel`, and `audpll_sel` come from MT2701 topckgen, so clock-tree correctness spans multiple drivers.
