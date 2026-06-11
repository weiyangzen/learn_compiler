# Research: sources/bpf-next/include/dt-bindings/reset/st,stm32mp25-rcc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/st,stm32mp25-rcc.h`
Purpose: STM32MP25 RCC reset binding with a dense zero-based peripheral list and an SCMI subset. Important symbols include `STM32MP25_LAST_RESET` as an explicit size marker and the `RST_SCMI_*` companion IDs. Dependencies/integration: used by both native RCC and SCMI-managed reset consumers. Risks/study notes: `LAST_RESET` is likely count-like metadata for driver bounds; keeping it aligned with the published list matters.
