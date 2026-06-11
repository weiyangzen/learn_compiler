# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-scp_adsp.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-scp_adsp.c`
Purpose: exposes the SCP AudioDSP gate. Important symbols: one no-setclr bank and one gate `scp_adsp_audiodsp` from `adsp_sel`. Dependencies/integration: DT compatible `mediatek,mt8192-scp_adsp`, simple probe/remove. Risks/study notes: trivial driver; useful only as a leaf consumer of the main top clock tree.
