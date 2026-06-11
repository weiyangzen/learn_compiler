# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2712-jpgdec.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-jpgdec.c`
MT2712 JPEG-decoder provider with inverse set/clr semantics and two clocks on a small register bank. Its role is narrow but it demonstrates a subsystem-specific root parent (`jpgdec_sel`) that is selected in the main MT2712 topckgen; risk is parent-chain debugging across files.
