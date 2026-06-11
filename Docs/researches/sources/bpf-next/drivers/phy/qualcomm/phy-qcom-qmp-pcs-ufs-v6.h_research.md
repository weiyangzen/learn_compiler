# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v6.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v6.h`
Purpose: v6 UFS PCS register map.

Important symbols/configuration:
- Adds `PCS_CTRL1`, G5 sync capability/wait, more HS gear controls, post-emphasis levels S4-S7, and revised offsets.

Dependencies/integration role:
- Supports newer high-speed UFS PHY generations.

Risks:
- Considerably richer feature surface; wrong generation mapping would corrupt advanced gear/sync behavior.

Study notes:
- v6 is the clearest sign of UFS feature growth beyond simple start/reset/ready sequencing.
