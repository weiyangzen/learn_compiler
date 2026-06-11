# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v7.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v7.h`
Purpose: V7 lane subset, structurally very close to V6. Important TX symbols cover clock buffer, band, interface, resistance, lane modes, emphasis enable, interface mode, VMODE, PI_QEC; RX symbols cover UCDR, adaptation thresholds, VGA/GM, EQ adaptor, signal detect, three RX mode banks, DFE timer/CTLE offset, DCC, VTH, and signal-detect calibration. Dependency/integration role: supports V7 USB/PCIe lane programming with V6-like logic. Risks/study notes: because only a subset is published, deeper V7 capabilities may live in other headers; do not assume absence equals unsupported hardware.
