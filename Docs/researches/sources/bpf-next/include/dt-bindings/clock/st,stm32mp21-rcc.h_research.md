# Research: sources/bpf-next/include/dt-bindings/clock/st,stm32mp21-rcc.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/st,stm32mp21-rcc.h`
Purpose: STM32MP21 RCC clock IDs for oscillators, PLLs, APB dividers, flexgen outputs, bus clocks, kernel clocks, and SCMI-exported subsets. Important symbols: `CK_FLEXGEN_07..63` model a large programmable clock fabric; `CK_SCMI_*` exposes a second namespace for firmware-mediated clocks. Dependencies/integration: shared by RCC driver, DT consumers, and SCMI clients; the SCMI section is a separate ABI, not an alias of the main RCC numbering. Risks/study: sparse numbering and missing values are intentional; never compress tables assuming contiguity.
