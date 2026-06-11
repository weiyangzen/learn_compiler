# Research: sources/bpf-next/include/dt-bindings/clock/cortina,gemini-clock.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/cortina,gemini-clock.h`
Purpose: Gemini clock/gate DT ABI. Important symbols: primary clocks (`RTC`, `AHB`, `APB`, `CPU`, `PCI`, `TVC`, `UART`) plus 13 gate IDs and `GEMINI_NUM_CLKS`. Dependencies/integration: used by the Gemini clock driver; `GEMINI_CLK_GATES` marks the first gate ID. Risks/study notes: gate IDs are part of the same namespace as base clocks, with `GEMINI_CLK_GATE_SECURITY` sharing the `GEMINI_CLK_GATES` value.
