# Research: sources/bpf-next/include/dt-bindings/clock/sun6i-rtc.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun6i-rtc.h`
Purpose: tiny RTC-domain clock namespace for sun6i. Important symbols: `CLK_OSC32K`, `CLK_OSC32K_FANOUT`, `CLK_IOSC`. Dependencies/integration: separate RTC clock provider, usually not the main CCU. Risks/study: these IDs represent RTC-generated roots, so they are conceptually different from bus/peripheral gate clocks in other sunxi headers.
