# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h6-r.h

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h6-r.h`
Tiny local header for the H6/H616 R-CCU that layers a few non-exported clock indices (`CLK_R_AHB`, `CLK_R_APB2`) on top of the included dt-binding clock/reset headers. Its role is mostly table sizing and sparse-index bookkeeping for the companion C file. Risk is low but structural: the file relies on external dt-binding IDs for most names, so local additions must preserve the intended holes and `CLK_NUMBER`.
