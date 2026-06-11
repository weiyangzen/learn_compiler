# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v4_20.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v4_20.h`
Purpose: minimal V4.20 PCS delta header defining only offsets that differ from or supplement baseline V4. Important symbols are `RX_SIGDET_LVL` and selected `EQ_CONFIG*` registers. Dependency/integration role: intended to layer on top of V4-era support when only a few addresses moved. Risks/study notes: because it is partial, users must know which baseline header supplies the rest of the map; mixing pure V4 and V4.20 values incorrectly would silently target wrong registers.
