# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-mfgcfg.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-mfgcfg.c`
Purpose: single-clock MT8183 GPU/mfg gate driver. Important symbols/config: `mfg_clks[]` contains only `mfg_bg3d`, parented by `mfg_sel`, and marks `CLK_SET_RATE_PARENT`; `mfg_desc.need_runtime_pm = true` signals the common helper to integrate runtime PM. Dependencies/integration: bound through `mediatek,mt8183-mfgcfg`; relies on topckgen for rate selection and on runtime PM for safe access. Risks/study notes: runtime-PM requirement is the main special behavior; GPU clock changes will propagate upward because of `CLK_SET_RATE_PARENT`.
