# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6779-venc.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-venc.c`
MT6779 video-encoder provider with inverse gates for larb, core VENC, JPEG encode, and GALS. It integrates via `mtk_clk_simple_probe()` and depends on `venc_sel`; study note: this file highlights that some codec leaves include interconnect (`gals`) clocks alongside engine clocks, so enable sequencing may matter beyond the obvious core gate.
