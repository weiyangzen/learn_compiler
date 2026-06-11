# Research: sources/bpf-next/include/dt-bindings/regulator/st,stm32mp25-regulator.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/regulator/st,stm32mp25-regulator.h`
Purpose: STM32MP25 SCMI voltage-domain IDs. Important symbols: many internal `VDDIO*` domains, STPMIC2 buck/LDO rails, and external `REGU0-4`. Dependencies: none. Integration: DTS uses these SCMI IDs to talk about voltage providers rather than direct PMIC registers. Risks/study: broadest STM32 SCMI regulator namespace here; note STPMIC2 replaces STPMIC1.
