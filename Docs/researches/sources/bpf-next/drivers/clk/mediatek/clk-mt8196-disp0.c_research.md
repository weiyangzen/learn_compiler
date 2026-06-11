# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-disp0.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-disp0.c`
- Purpose: MT8196 `disp0` gate driver for the first display subsystem cluster.
- Key symbols/config: normal and HW voter-backed gates (`GATE_MM*` vs `GATE_HWV_MM*`), two register banks plus matching HWV banks, and `CLK_OPS_PARENT_ENABLE` on most entries. Parents are uniformly `disp`.
- Integration/deps/risks: platform-ID registration via `mtk_clk_pdev_probe`; depends heavily on HW voter register layout and the `disp` root from topckgen2. Good study targets are the many DLI/DLO async gates and where HWV vs non-HWV control was chosen.
