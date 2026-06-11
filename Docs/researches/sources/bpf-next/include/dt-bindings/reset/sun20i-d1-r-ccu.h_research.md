# Research: sources/bpf-next/include/dt-bindings/reset/sun20i-d1-r-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun20i-d1-r-ccu.h`
Purpose: Allwinner D1 R-CCU reset bindings for always-on/RTC-side peripherals. Important symbols are the small `RST_BUS_R_*` set. Dependencies/integration: separate provider from the main CCU, typically used for R-domain peripherals. Risks/study notes: same peripheral category can exist in both main and R domains across Allwinner SoCs; provider selection matters.
