# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6795-vencsys.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-vencsys.c`
- Purpose: MT6795 video encoder/JPEG gate driver.
- Important symbols/config: `venc_clks[]` gates `larb`, `venc`, `jpgenc`, and `jpgdec` from `venc_sel`.
- Dependencies/integration: Another `mtk_clk_simple_probe` consumer using a local descriptor and inverted gate ops.
- Risks: All four gates share the same parent, so upstream `venc_sel` errors affect the entire block.
- Study notes: Mirrors `vdecsys` structurally; compare the register layout and parent use.
