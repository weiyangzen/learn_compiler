# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v4.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v4.h`
- Purpose: V4-specific DP PHY offset definitions with shifted AUX/status/lane-control locations relative to V3.
- Important symbols: `QSERDES_V4_DP_PHY_AUX_INTERRUPT_MASK/CLEAR`, `...VCO_DIV`, `...TX0_TX1_LANE_CTL`, `...TX2_TX3_LANE_CTL`, `...AUX_INTERRUPT_STATUS`, `...STATUS`.
- Dependencies/integration: used by V4/V5-style combo configurations and by shared V4 calibration/bring-up code.
- Risks: callers must pair these offsets with the right status-bit expectations; the header itself offers no semantic grouping beyond names.
- Study notes: V4 introduces the `AUX_INTERRUPT_STATUS` offset used by later hardware families.
