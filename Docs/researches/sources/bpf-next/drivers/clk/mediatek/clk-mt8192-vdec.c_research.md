# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-vdec.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-vdec.c`
Purpose: video decoder gate provider with separate normal and SOC-facing clock domains. Important symbols: three inverted gate banks, `vdec_clks`, `vdec_soc_clks`, two descriptors selected by compatible. Dependencies/integration: DT compatibles `mediatek,mt8192-vdecsys` and `..._soc`, parent `vdec_sel`. Risks/study notes: visible symmetry with later MT8195/8188 implementations; active/non-active split in MT8192 is slightly richer than MT8195.
