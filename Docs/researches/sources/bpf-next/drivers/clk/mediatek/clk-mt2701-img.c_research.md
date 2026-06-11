# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2701-img.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-img.c`
MT2701 image-subsystem gate table with standard set/clr registers and `mm_sel` parent usage for JPEG/VENC-related image engines. It is a pure descriptor-driven provider using `mtk_clk_simple_probe()`; study note: it shows how some multimedia subdomains depend on the shared multimedia root instead of dedicated PLL parents.
