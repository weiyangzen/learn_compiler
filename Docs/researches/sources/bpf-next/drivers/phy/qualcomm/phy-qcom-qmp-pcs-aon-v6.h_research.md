# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-aon-v6.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-aon-v6.h`
Purpose: register-offset header for QMP v6 PCS_AON block.

Important symbols/configuration:
- `QPHY_V6_PCS_AON_CLAMP_ENABLE` at `0x00`.

Dependencies/integration role:
- Pure macro header; intended for drivers that need always-on PCS clamp control on v6 PHYs.

Risks:
- Only one offset is defined, so callers must know surrounding register model elsewhere.

Study notes:
- This file is a versioned address map fragment, not logic.
