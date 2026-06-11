# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2712-bdp.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-bdp.c`
MT2712 BDP leaf provider with one no-setclr gate bank and a display/video-focused clock list. It is fully data-driven with `mtk_clk_simple_probe()`, depends on `mm_sel`, `di_sel`, and `tvd_sel` parents from the main driver, and the key study point is the denser naming convention (`bdp_*`) versus MT2701’s more literal block names.
