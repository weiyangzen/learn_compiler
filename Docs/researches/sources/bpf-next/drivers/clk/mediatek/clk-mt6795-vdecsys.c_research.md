# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6795-vdecsys.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-vdecsys.c`
- Purpose: MT6795 video decoder gate driver.
- Important symbols/config: Two inverted gate banks; `vdec_clks[]` exposes decoder engine clock and LARB clock.
- Dependencies/integration: Simple `mtk_clk_desc` behind compatible `"mediatek,mt6795-vdecsys"`.
- Risks: Inverted set/clear ops (`mtk_clk_gate_ops_setclr_inv`) are hardware-specific; reusing the wrong gate ops would invert enable semantics.
- Study notes: Small but useful example of domain-local gates with different polarity from the more common set/clear gates.
