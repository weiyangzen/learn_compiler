# Research: sources/bpf-next/include/dt-bindings/reset/stm32mp13-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/stm32mp13-resets.h`
Purpose: STM32MP13 reset IDs following the same hardware-encoded style as STM32MP1, with a tiny SCMI subset. Important symbols are the large literal reset values and `RST_SCMI_LTDC`/`RST_SCMI_MDMA`. Dependencies/integration: consumed by the RCC reset provider and optionally SCMI. Risks/study notes: encoded-value style means holes and ordering carry meaning; treat them as register-derived constants, not enum positions.
