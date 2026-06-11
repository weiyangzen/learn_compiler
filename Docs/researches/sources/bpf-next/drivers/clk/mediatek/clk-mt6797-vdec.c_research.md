# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6797-vdec.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797-vdec.c`
- Purpose: MT6797 video decoder gate driver.
- Important symbols/config: Two register banks; `vdec_clks[]` includes `cken_eng`, `active`, `cken`, and `larb1_cken`.
- Dependencies/integration: Exposed through `mtk_clk_simple_probe` with compatible `"mediatek,mt6797-vdecsys"`.
- Risks: The separate `active` and `cken` gates suggest finer-grained hardware sequencing; clients that only reason about one logical clock may miss dependencies.
- Study notes: Slightly richer than the MT6795 vdec file because it models multiple decoder-local enables.
