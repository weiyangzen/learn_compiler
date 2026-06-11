# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-ovl0.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-ovl0.c`
- Purpose: MT8196 OVL0 clock provider for overlay/exdma/blender/output-processing and associated DMA/SMI links.
- Key symbols/config: two gate banks, both controlled through HW voter-backed set/clear ops, with all parents on `disp`.
- Integration/deps/risks: platform-ID driver using `mtk_clk_pdev_probe`. Because every gate is HWV-controlled, bad HWV offsets would affect the entire overlay domain rather than a single leaf.
