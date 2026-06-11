# Research: sources/bpf-next/include/dt-bindings/regulator/samsung,s2mpg10-regulator.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/regulator/samsung,s2mpg10-regulator.h`
Purpose: Samsung S2MPG10/S2MPG11 external-control signal selectors for regulators. Important symbols: `S2MPG10_EXTCTRL_*`, `S2MPG11_EXTCTRL_*`, with comments listing which regulators support which signals. Dependencies: none. Integration: DTS can hand control of specific regulators to external pins/signals rather than software. Risks/study: this is not a mode enum; it is a mux over external enable sources, and support differs substantially between regulators and PMIC generations.
