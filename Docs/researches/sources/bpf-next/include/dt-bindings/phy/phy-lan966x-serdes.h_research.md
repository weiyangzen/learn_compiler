# Research: sources/bpf-next/include/dt-bindings/phy/phy-lan966x-serdes.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/phy/phy-lan966x-serdes.h`
Purpose: lane-index encoding helpers for LAN966x SERDES and RGMII blocks. Important symbols: arithmetic macros `CU(x)`, `SERDES6G(x)`, `RGMII(x)`, and corresponding `*_MAX` / `SERDES_MAX` limits. Dependencies/integration: lets DT and drivers refer to heterogeneous lane groups in one linear namespace. Risks/study notes: values are computed rather than listed, so understanding the ranges matters more than memorizing individual numbers.
