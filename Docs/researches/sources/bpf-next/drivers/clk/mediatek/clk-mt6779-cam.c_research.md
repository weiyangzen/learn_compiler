# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6779-cam.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-cam.c`
MT6779 camera leaf with one set/clr bank and gates for multiple larbs, SENINF, CAMSV[0-3], CCU, and a fake engine. Integration is straightforward via `mtk_clk_simple_probe()`; main study note is the expanded camera memory fabric versus smaller SoCs.
