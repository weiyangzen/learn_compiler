# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun55i-a523.c

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun55i-a523.c`
Main A523 CCU driver and the densest file in this set: it models many multi-output PLLs by exposing separate register-backed and fixed-factor children, then builds the full bus/module tree for display, multimedia, storage, serial, USB, HDMI/MIPI/eDP, CSI/ISP, DSP, fanout clocks, NPU, and resets. Important symbols/config include the per-PLL helper arrays (`*_hws`) used to share derived parents, the extensive use of `_DATA`, `_HW`, `_HWS`, dual-divider, predivider, and update-bit CCU macros, plus `sun55i_a523_ccu_probe()` which globally enables PLL bits and forces `PLL_AUDIO0` divider fields that the generic model does not represent. Dependencies are sunxi CCU infrastructure, `../clk.h`, and direct dt-binding headers; major study/risk areas are the high amount of SoC-specific modeling policy (multi-output PLL decomposition, OHCI fixed-prediv behavior, anonymous/reset comments like `RST_BUS_3`, BSP-backed reset interpretations, and fanout clock composition), making this file both the ABI surface and the hardware knowledge base for A523 clocks.
