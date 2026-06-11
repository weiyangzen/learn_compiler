# Research: sources/bpf-next/include/dt-bindings/clock/qcom,nord-segcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,nord-segcc.h`
Purpose: Nord SE_GCC binding for EMAC and QUP infrastructure. Important symbols cover two Ethernet MAC pipelines with PHY/PTP/RGMII/XGXS-related clocks, QUP wrapper 0/1 clocks, two EMAC GDSCs, and a small reset set. Risk: EMAC0 and EMAC1 namespaces are near-mirror images, so instance mixups are the main hazard.
