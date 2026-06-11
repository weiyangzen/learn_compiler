# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v4.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v4.h`
Purpose: extensive V4 TX/RX lane map with BIST, PRBS, PWM, DFE, IDAC, JTAG observation, jitter injection, and multi-word RX mode programming. Important symbols include TX BIST patterning and lane calibration controls, RX UCDR families, IDAC controls, `DFE_*`, `TX_ADAPT_*`, `RX_EQU_ADAPTOR_*`, signal detect, jitter/PPM generators, `RX_MODE_00/01/10_*`, and numerous analog observation/status registers. Dependency/integration role: foundational low-level lane definition for V4-era USB/UFS/PCIe PHY tuning. Risks/study notes: this is the first very dense lane map; many later headers are deltas or reduced subsets of this feature space.
