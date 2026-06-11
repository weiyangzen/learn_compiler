# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v5.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v5.h`
Purpose: v5 UFS PCS register map.

Important symbols/configuration:
- Similar to v4 with added `RX_SIGDET_CTRL1`; mostly same control families.

Dependencies/integration role:
- Versioned UFS offset source for newer PHYs.

Risks:
- Header comment/order is slightly inconsistent, but offsets are straightforward.

Study notes:
- v5 appears evolutionary, not a full remap.
