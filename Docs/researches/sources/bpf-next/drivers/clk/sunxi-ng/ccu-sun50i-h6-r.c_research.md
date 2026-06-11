# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h6-r.c

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-h6-r.c`
PRCM/R-CCU driver for H6/H616 always-on domain clocks: it models `ar100`, `r-ahb`, `r-apb1`, `r-apb2`, a small set of gate clocks, IR/W1 module clocks, and two SoC-specific descriptors selected by compatible string. Important configuration is in the shared parent/predivider setup (`ar100_r_apb2_parents`, `ar100_r_apb2_predivs`), the split `sun50i_h6_r_hw_clks` vs `sun50i_h616_r_hw_clks`, and the matching reset maps that intentionally expose fewer clocks/resets on H616. Dependencies are the sunxi CCU helpers and `ccu-sun50i-h6-r.h`; risk/study notes are explicit in comments: several definitions are BSP-derived or guessed, especially the W1 clock and some bus relationships, so this file is partly hardware-reconstruction rather than purely manual-derived modeling.
