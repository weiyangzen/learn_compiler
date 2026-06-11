# Research: sources/bpf-next/include/dt-bindings/clock/sun50i-h6-r-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun50i-h6-r-ccu.h`
Purpose: H6 always-on R CCU IDs. Important symbols: `CLK_AR100`, APB1/APB2 clocks, IR/W1 functional clocks, RSB and RTC buses. Dependencies/integration: separate provider for low-power peripherals. Risks/study: this header has both bus gate IDs and standalone functional IDs (`CLK_IR`, `CLK_W1`); DT consumers may need both depending on driver design.
