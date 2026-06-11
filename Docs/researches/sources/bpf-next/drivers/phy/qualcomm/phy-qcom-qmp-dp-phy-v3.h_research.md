# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v3.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v3.h`
- Purpose: V3-specific DP PHY register offsets.
- Important symbols: `QSERDES_V3_DP_PHY_AUX_INTERRUPT_MASK/CLEAR/BIST_CFG`, `...VCO_DIV`, `...TX0_TX1_LANE_CTL`, `...TX2_TX3_LANE_CTL`, `...STATUS`.
- Dependencies/integration: used by `phy-qcom-qmp-combo.c` for V3 DP AUX setup, lane control, and status polling.
- Risks: offsets only; no type safety around mixing V3 definitions with other `regs` layouts.
- Study notes: compare with V4/V6/V8 headers to see why the combo driver routes many accesses through `cfg->regs[...]` instead of hard-coded offsets.
