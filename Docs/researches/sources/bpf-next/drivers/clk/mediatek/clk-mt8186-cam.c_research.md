# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-cam.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-cam.c`
Purpose: gate driver for MT8186 camera domains, including main camsys and two raw subdomains. Important symbols/config: one register layout is reused for `cam_clks`, `cam_rawa_clks`, and `cam_rawb_clks`; `of_match_clk_mt8186_cam` selects the matching `mtk_clk_desc` for `camsys`, `camsys_rawa`, or `camsys_rawb`; parents are uniformly `top_cam`. Dependencies/integration: simple-probe compatible matching, dependent on `top_cam` from topckgen. Risks/study notes: the same gate macro/register set is reused across three compatibles, so exported clock IDs depend entirely on the selected descriptor.
