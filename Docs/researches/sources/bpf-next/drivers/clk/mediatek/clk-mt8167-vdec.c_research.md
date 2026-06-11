# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8167-vdec.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8167-vdec.c`
Purpose: gate-only clock driver for MT8167 video decoder hardware. Important symbols/config: two gate banks use inverted set/clear ops; `vdec_clks[]` exposes `vdec_cken` parented by `rg_vdec` and `vdec_larb1_cken` parented by `smi_mm`; `vdec_desc` is bound via `mediatek,mt8167-vdecsys`. Dependencies/integration: depends on `rg_vdec` and `smi_mm` clocks from the MT8167 top/MM hierarchy. Risks/study notes: inverted gate ops mean “set” semantics are reversed versus many other blocks; that is the first place to check if enable polarity looks wrong.
