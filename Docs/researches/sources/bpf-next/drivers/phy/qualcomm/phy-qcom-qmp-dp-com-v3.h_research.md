# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-com-v3.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-com-v3.h`
- Purpose: minimal register-offset header for the DP COM block used by QMP V3/V4 combo PHY logic.
- Important symbols: `QPHY_V3_DP_COM_PHY_MODE_CTRL`, `...SW_RESET`, `...POWER_DOWN_CTRL`, `...TYPEC_CTRL`, `...RESET_OVRD_CTRL`.
- Dependencies/integration: consumed by `phy-qcom-qmp-combo.c` to drive combo-mode selection, software resets, and Type-C orientation control.
- Risks: header only defines offsets, so correctness depends entirely on the caller combining them with the right bit definitions and hardware generation.
- Study notes: this is the COM-layer counterpart to the DP PHY headers; it covers shared control, not lane/AUX details.
