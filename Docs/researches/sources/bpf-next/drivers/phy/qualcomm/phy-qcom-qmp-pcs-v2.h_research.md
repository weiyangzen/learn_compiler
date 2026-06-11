# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v2.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v2.h`
Purpose: QMP V2 PCS offsets for early PHY generations, with both shared and protocol-specific status locations. Important symbols include reset/start/power-down controls, power-state configs, lock-detect config, FLL control/count registers, autonomous mode control, LFPS IRQ registers, and split status offsets `QPHY_V2_PCS_USB_PCS_STATUS` vs `QPHY_V2_PCS_PCI_PCS_STATUS`. Dependency/integration role: forms the V2 PCS register contract for code that programs link bring-up, lock checks, and USB/PCIe status reads. Risks/study notes: sparse map compared with later versions means later driver features may not exist here; the separate USB/PCI status offsets show protocol multiplexing inside one PCS generation.
