# Research: sources/bpf-next/include/dt-bindings/clock/sun50i-a64-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun50i-a64-ccu.h`
Purpose: Allwinner A64 CCU binding. Important symbols: PLL/root clocks, many `CLK_BUS_*` gates, module clocks, USB PHY/OHCI clocks, DRAM gates, and display/audio/video clocks. Dependencies/integration: DT consumers use these IDs against the A64 CCU provider. Risks/study: sparse numbering and missing values near OHCI (`90`, `92`) are ABI artifacts, not mistakes to “clean up.”
