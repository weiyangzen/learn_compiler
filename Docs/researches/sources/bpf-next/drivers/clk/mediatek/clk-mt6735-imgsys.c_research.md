# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6735-imgsys.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-imgsys.c`
MT6735 image-subsystem gate provider with a single set/clr/status bank and eight camera/image clocks. Integration is via `mtk_clk_simple_probe()` and `mtk_clk_desc`; risk is low, with the main thing to verify being the `mm_sel` parent dependency for all listed gates.
