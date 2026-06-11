# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v6.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v6.h`
Purpose: baseline V6 PCS map for USB/PCIe generations, again exposing only the offsets the driver needs. Important symbols include `G12S1_TXDEEMPH_M6DB`, `G3S2_PRE_GAIN`, `CDR_RESET_TIME`, align detect, and `EQ_CONFIG1/2/5` in addition to standard control/status registers. Dependency/integration role: used by V6 PHY init sequences and training tables. Risks/study notes: very close to V7/V8 in structure, so mistakes are more likely to come from assuming identical offsets when only some fields match.
