# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6765-cam.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-cam.c`
MT6765 camera-subsystem provider with standard set/clr gate ops over one bank and clocks for CAM, CAMTG, SENINF, CAMSV, and CCU. Integration is via `mtk_clk_simple_probe()`; risk is minimal beyond correct `mm_ck` parent registration in the main tree.
