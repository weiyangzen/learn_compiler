# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-mfg.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-mfg.c`
Purpose: single-clock GPU gate driver for MT8186. Important symbols/config: `mfg_clks[]` exports `mfg_bg3d`, parented by `top_mfg`, with `CLK_SET_RATE_PARENT` so GPU rate changes can flow upward. Dependencies/integration: simple-probe compatible `mediatek,mt8186-mfgsys`, depending on topckgen and likely power-domain management elsewhere. Risks/study notes: only one leaf clock is visible here, so any GPU DVFS behavior mostly lives above this layer.
