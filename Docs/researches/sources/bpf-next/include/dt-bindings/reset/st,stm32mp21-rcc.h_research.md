# Research: sources/bpf-next/include/dt-bindings/reset/st,stm32mp21-rcc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/st,stm32mp21-rcc.h`
Purpose: STM32MP21 RCC reset IDs for many peripherals plus a small SCMI reset subset. Important symbols are peripheral `_R` entries and separate `RST_SCMI_*` IDs for secure/remote-managed resets. Dependencies/integration: DT may reference the RCC provider or SCMI provider depending on reset ownership. Risks/study notes: unlike older STM32MP1 headers, IDs are dense and zero-based; the SCMI namespace is independent and should not be mixed with RCC numeric values.
