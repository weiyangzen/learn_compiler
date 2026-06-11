# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6735-vencsys.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-vencsys.c`
MT6735 venc leaf provider with inverse gates for larb3, VENC, JPEG encode, and JPEG decode, all parented from `mm_sel`. It is simple and data-driven; main study note is that JPEG functionality is modeled inside vencsys here rather than as a separate jpgdec leaf.
