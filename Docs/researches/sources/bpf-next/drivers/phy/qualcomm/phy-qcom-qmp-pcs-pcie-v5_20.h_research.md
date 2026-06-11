# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v5_20.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v5_20.h`
Purpose: v5.20 PCIe PCS offset definitions.

Important symbols/configuration:
- Adds Gen3/Gen4 RXEQ eval, Gen4 pre-gain, RX margining config, plus lane1 controls.

Dependencies/integration role:
- Used by Gen4-capable v5.20 PHY configs such as `sm8450`, `sa8775p`, `sdx65`.

Risks:
- Macro naming mixes `QPHY_V5_20_*` and `QPHY_PCIE_V5_20_*`; callers must use exact names.

Study notes:
- This header marks the shift where margining/FOM knobs become prominent in PCIe Gen4 flows.
