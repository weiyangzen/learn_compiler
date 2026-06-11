# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2701-vdec.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-vdec.c`
MT2701 video-decoder clock leaf with two inverse gate banks, one for core decode and one for larb access. It integrates through the common leaf-driver path and depends on `vdec_sel`/`mm_sel` parents from the main driver; study note: tiny file, but register polarity differs from non-video subsystems.
