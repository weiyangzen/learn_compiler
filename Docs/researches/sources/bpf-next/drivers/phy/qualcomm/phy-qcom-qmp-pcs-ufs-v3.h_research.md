# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v3.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v3.h`
Purpose: v3 UFS PCS offset definitions.

Important symbols/configuration:
- Adds mid-term and multi-lane control compared with v2; adjusts TX/RX offsets.

Dependencies/integration role:
- UFS-specific versioned register map.

Risks:
- Sparse map; assumes driver knows which omitted registers are irrelevant.

Study notes:
- Multi-lane control appears explicitly from v3 onward.
