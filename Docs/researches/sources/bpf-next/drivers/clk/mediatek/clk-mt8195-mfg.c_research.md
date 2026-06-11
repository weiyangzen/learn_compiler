# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-mfg.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-mfg.c`
Purpose: single-gate GPU clock provider. Important symbols: `mfg_bg3d` gate with `CLK_SET_RATE_PARENT`, parent `mfg_ck_fast_ref`. Dependencies/integration: DT compatible `mediatek,mt8195-mfgcfg`, simple probe/remove; paired with special fast-ref mux in topckgen. Risks/study notes: same DVFS-sensitive pattern as MT8188.
