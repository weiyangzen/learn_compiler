# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-disp1.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-disp1.c`
- Purpose: MT8196 `disp1` gate driver for another display-output slice with DP/DSI/DVO/merge/split blocks.
- Key symbols/config: two register banks with HWV mirrors, all gates built by `GATE_HWV_MM10/MM11`, and mixed parents including `disp`, `clk26m`, `dp0`, and `dp1`.
- Integration/deps/risks: registered by platform ID; parent names tie directly to MT8196 top clocks. Some exposed names (`mm1_DP_CLK`, `mm1_CLK0`) are terse and hardware-facing, so DT ID usage matters more than string readability.
