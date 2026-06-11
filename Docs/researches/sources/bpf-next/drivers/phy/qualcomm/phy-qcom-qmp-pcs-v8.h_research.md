# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v8.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v8.h`
Purpose: V8 PCS map for USB/PCIe, pared down to the driver-relevant subset. Important symbols include standard controls, lock detect, refgen request, signal detect, receiver-detect delays, `CDR_RESET_TIME`, align detect, `PCS_TX_RX_CONFIG`, and EQ config. Dependency/integration role: core PCS offset source for 2025-era V8 PHY support. Risks/study notes: unlike V6/V7, this header omits explicit `G12S1_TXDEEMPH_M6DB`/`G3S2_PRE_GAIN`, so those may have moved to other headers or stopped being needed; do not assume feature omissions are accidental.
