# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v6_n4.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v6_n4.h`
Purpose: V6 N4 lane subset for both TX and RX. Important TX symbols are basic drive/bias/polarity/lane mode/band/interface values; RX symbols emphasize rate2 UCDR values, IVCM calibration, DFE, VGA/GM, signal detect, CTLE post-cal offset, Q-PI bias, explicit UCDR PI/SB2 controls, DFE DAC enable, many rate0/1/rate2 mode words, summer calibration speed mode, and backup control. Dependency/integration role: variant-specific lane binding for N4 hardware. Risks/study notes: compared with generic V6, RX mode and PI control blocks have shifted far later in the address space, so reusing generic tables would be unsafe.
