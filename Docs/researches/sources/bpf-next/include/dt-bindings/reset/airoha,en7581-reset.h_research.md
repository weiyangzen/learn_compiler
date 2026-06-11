# Research: sources/bpf-next/include/dt-bindings/reset/airoha,en7581-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/airoha,en7581-reset.h`
Purpose: Airoha EN7581 reset-line IDs. Important symbols: extended EN7523-style list with extra UART/I2C/eMMC/SOE/PCIe2/XFP/USB host P1/U3 PHY resets. Dependencies: none. Integration: DTS uses these IDs against the EN7581 reset controller. Risks/study: like EN7523, IDs span multiple register banks in one flat namespace.
