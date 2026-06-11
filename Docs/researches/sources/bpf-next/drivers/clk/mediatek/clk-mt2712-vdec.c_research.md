# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2712-vdec.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-vdec.c`
MT2712 video-decoder leaf exposing one core clock and two larb/imgrz clocks across two inverse gate banks. It is another simple descriptor provider; study note: compare its split-bank layout with MT2701/MT6779 vdec files to see recurring hardware design patterns.
