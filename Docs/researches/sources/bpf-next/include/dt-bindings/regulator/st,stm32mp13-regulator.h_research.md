# Research: sources/bpf-next/include/dt-bindings/regulator/st,stm32mp13-regulator.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/regulator/st,stm32mp13-regulator.h`
Purpose: STM32MP13 SCMI voltage-domain IDs. Important symbols: internal regulator IDs, STPMIC1 regulator IDs, and external regulator slots `REGU0-4`. Dependencies: none. Integration: DTS SCMI-regulator consumers use these numeric domain IDs with the SCMI protocol provider. Risks/study: this is closer to a voltage-domain ID map than a “mode” header; keep it separate from normal regulator-mode bindings.
