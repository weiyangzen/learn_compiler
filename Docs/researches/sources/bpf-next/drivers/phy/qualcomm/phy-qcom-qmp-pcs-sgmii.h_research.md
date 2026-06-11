# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-sgmii.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-sgmii.h`
Purpose: generic PCS register offsets for SGMII-mode PHY control.

Important symbols/configuration:
- Start, power-down, software reset, ready status, TX drive and termination controls, `SGMII_MISC_CTRL8`.

Dependencies/integration role:
- Cross-protocol header for non-PCIe QMP drivers.

Risks:
- Shares generic `QPHY_PCS_*` names that could be confused with PCIe/UFS generic PCS symbols.

Study notes:
- Included in this subset as part of the broader QMP register-header family.
