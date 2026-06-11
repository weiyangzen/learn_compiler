# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v2.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v2.h`
Purpose: v2 UFS PCS offset definitions.

Important symbols/configuration:
- PHY start/power-down, TX drive/post-emphasis levels, RX timing/sigdet controls, ready status.

Dependencies/integration role:
- For UFS QMP drivers, not directly used by the PCIe source shown.

Risks:
- Uses older naming/layout conventions; not interchangeable with later UFS versions.

Study notes:
- Good baseline for seeing how QMP PCS layouts evolved across protocols and generations.
