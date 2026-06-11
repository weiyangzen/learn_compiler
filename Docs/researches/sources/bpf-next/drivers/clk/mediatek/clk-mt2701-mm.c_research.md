# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2701-mm.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-mm.c`
MT2701 multimedia/display provider using two gate banks (`disp0/disp1`) and a platform-ID-based probe path (`mtk_clk_pdev_probe`) instead of OF match data. The file encodes the DDP/MDP display pipeline clock graph, with parents like `dpi1_sel`, `apll_sel`, and `tve_sel`; risk is broad fan-out, so one bad parent or wrong gate polarity can break multiple display/audio-output blocks.
