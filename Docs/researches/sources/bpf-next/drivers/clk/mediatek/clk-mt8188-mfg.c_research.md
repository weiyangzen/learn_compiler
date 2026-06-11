# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-mfg.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-mfg.c`
Purpose: single-gate GPU manufacturing/3D clock provider. Important symbols: `GATE_MFG` sets `CLK_SET_RATE_PARENT`, exposing `mfgcfg_bg3d` from parent `mfg_ck_fast_ref`. Dependencies/integration: DT compatible `mediatek,mt8188-mfgcfg`, simple probe/remove; depends on top clockgen to define the special GPU parent mux. Risks/study notes: GPU DVFS behavior depends on parent-rate propagation, so the flag is intentional and significant.
