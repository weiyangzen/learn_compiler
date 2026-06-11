# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v4_20.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v4_20.h`
Purpose: reduced PCIe PCS map for v4.20 PHYs.

Important symbols/configuration:
- Key PCIe controls: endpoint refclk drive, oscillator-detect action, Gen3/Gen4 RXEQ eval times, Gen4 EQ config.
- Lane1-specific signal mux/switch controls.

Dependencies/integration role:
- Used by `sdx55`-family style configs and EP lane1 programming paths.

Risks:
- Partial map only; offsets absent here may still exist in hardware but are not needed by visible code.

Study notes:
- Version suffixes like `_v4_20` correspond to meaningful register layout changes, not minor cosmetic revisions.
