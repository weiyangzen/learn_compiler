# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v6_20.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v6_20.h`
Purpose: V6.20 PCIe/USB PCS delta map, focused on offsets that moved from baseline V6. Important symbols are moved TX de-emphasis/pre-gain, `COM_ELECIDLE_DLY_SEL`, split `TX_RX_CONFIG1/2`, and `EQ_CONFIG4/5`. Dependency/integration role: supports later V6.20 hardware without duplicating the whole register map. Risks/study notes: naming differs from plain V6 (`PCS_TX_RX_CONFIG` vs `TX_RX_CONFIG1/2`), so porting tables between them needs field-by-field review.
