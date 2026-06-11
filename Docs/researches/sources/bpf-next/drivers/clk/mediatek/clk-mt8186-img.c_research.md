# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-img.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-img.c`
Purpose: leaf gate driver for MT8186 image subsystem 1 and 2. Important symbols/config: `img1_clks[]` covers larbs, DIP, and GALS; `img2_clks[]` covers larbs, MFB, WPE, MSS, and GALS; both sets use the same register layout and are chosen by compatible `imgsys1` vs `imgsys2`. Dependencies/integration: relies on parent `top_img1` for all gates and uses `mtk_clk_simple_probe`. Risks/study notes: both descriptors currently use `top_img1` as parent, so cross-check whether that is intentional when studying IMG2 throughput paths.
