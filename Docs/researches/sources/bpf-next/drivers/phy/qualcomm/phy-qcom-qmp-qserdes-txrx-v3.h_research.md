# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v3.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v3.h`
Purpose: V3 generic TX/RX lane map, very close to V2. Important symbols are effectively the same categories: TX emphasis/drive/lane mode/interface and RX UCDR, EQ adaptor, signal-detect, band/interface, and `RX_MODE_*` registers. Dependency/integration role: gives V3 consumers a dedicated namespace despite near-compatibility with V2. Risks/study notes: because V2 and V3 look almost identical, verification should focus on exact offsets rather than assuming interchangeability.
