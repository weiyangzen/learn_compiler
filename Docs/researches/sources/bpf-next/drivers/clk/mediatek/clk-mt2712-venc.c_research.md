# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2712-venc.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-venc.c`
MT2712 video-encoder leaf with three inverse gates for SMI, core VENC, and larb6 access. It depends on `mm_sel`, `venc_sel`, and `jpgdec_sel` parents from the main tree; risk is cross-subsystem parent dependency for a leaf driver that otherwise looks trivial.
