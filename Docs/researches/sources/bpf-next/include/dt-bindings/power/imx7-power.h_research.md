# Research: sources/bpf-next/include/dt-bindings/power/imx7-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/imx7-power.h`
Purpose: i.MX7 top-level power-domain IDs. Important symbols: `MIPI_PHY`, `PCIE_PHY`, and `USB_HSIC_PHY`. Dependencies: none. Integration: DTS associates devices with these scarce power islands. Risks/study: only PHY domains are exposed here, so the controller scope is narrow.
