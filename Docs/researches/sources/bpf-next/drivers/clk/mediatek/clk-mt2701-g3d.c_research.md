# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2701-g3d.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-g3d.c`
Minimal MT2701 GPU clock provider: one gate (`g3d_core`) plus one reset bank. Integration is straightforward through `mtk_clk_simple_probe()`, with `mfg_sel` parent dependency from the main MT2701 driver; study note: this file is a clean example of the small leaf-driver pattern used repeatedly in the subtree.
