# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-mm.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-mm.c`
Purpose: display/MM gate provider using platform-device ID matching. Important symbols: three gate banks, many display and MDP leaves, special clocks for DSI/DPI/26MHz/32kHz in bank 2. Dependencies/integration: platform device name `clk-mt8192-mm`, `mtk_clk_pdev_probe/remove`, parents mainly `disp_sel` plus `dpi_sel`, `clk26m`, `clk32k`. Risks/study notes: mixed functional and reference clocks inside one provider means rate-tree mistakes can affect both pixel path and housekeeping clocks.
