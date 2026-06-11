# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2712-img.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-img.c`
MT2712 image-subsystem clock provider using `no_setclr` semantics and parent references to `mm_sel` and external `csi0`. Integration is via `mtk_clk_simple_probe()`; risk/study note: `csi0` is not defined here, so correctness depends on the top driver exporting that fixed clock name exactly.
