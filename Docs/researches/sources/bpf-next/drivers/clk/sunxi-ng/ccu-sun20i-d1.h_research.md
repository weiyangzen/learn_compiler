# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1.h

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1.h`
D1 main CCU numbering header. It imports the clock/reset dt-bindings and defines `CLK_NUMBER` as `CLK_BUS_CAN1 + 1`, matching the highest exported ID expected by the main driver.

Its job is purely index bookkeeping for the onecell export table and reset namespace used by `ccu-sun20i-d1.c`. Risk is that the file encodes an ABI assumption: the last public clock ID is `CLK_BUS_CAN1`, even though the C file internally defines many more derived clocks. Study note: only clocks meant for DT consumers need stable exported indices; internal helper clocks do not.
