# Research: sources/bpf-next/include/dt-bindings/reset/imx7-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/imx7-reset.h`
Purpose: i.MX7 reset-line IDs. Important symbols: A7 core/debug/ETM/L2 resets, M4 resets, HSIC/USB PHY, MIPI PHY, PCIe logical controls, DDRC resets, and `IMX7_RESET_NUM`. Dependencies: none. Integration: DTS reset consumers use these indices with the SRC/reset provider. Risks/study: several entries are control/stall-like lines (`PCIE_CTRL_APPS_EN/TURNOFF`) rather than pure reset wires.
