# Research: sources/bpf-next/include/dt-bindings/clock/mt6797-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt6797-clk.h`
Purpose: MT6797 binding header covering top muxes and derived clocks, apmixed PLLs, infra, image, MM, VDEC, and VENC. Important symbols use a mux-centric naming style (`CLK_TOP_MUX_*`) unlike later MTK headers.
Dependencies/integration: indicates the driver likely models top clocks primarily as selectable mux outputs plus named PLL divisions. Risks/study notes: compared with later MTK files, this one is narrower and more mux-focused; the distinction between `*_MUX_*` and direct PLL/divider outputs is central to understanding the tree.
