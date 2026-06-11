# Research: sources/bpf-next/include/dt-bindings/reset/stm32mp1-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/stm32mp1-resets.h`
Purpose: STM32MP1 reset binding using hardware-encoded numeric IDs instead of dense zero-based enumeration, plus an SCMI subset. Important symbols are the large literal values like `MCU_HOLD_BOOT_R 2144` or `TIM2_R 19456`, which likely encode bus/register position. Dependencies/integration: DTS and reset driver rely on these exact encoded IDs; SCMI IDs are a separate compact namespace. Risks/study notes: these numbers are not arbitrary orderings and should not be compacted.
