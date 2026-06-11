# Research: sources/bpf-next/include/dt-bindings/phy/phy-qcom-qmp.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/phy/phy-qcom-qmp.h`
Purpose: clock and PHY index constants for Qualcomm QMP blocks. Important symbols: clock indices for USB4/USB3/DP combos (`QMP_USB43DP_*`) and PCIe (`QMP_PCIE_*`), plus PHY indices for USB3 vs DP halves. Dependencies/integration: used by DT clock/phy specifiers and QMP drivers that expose multiple child outputs. Risks/study notes: the same small integers are reused per logical group, so consumers need the correct property context.
