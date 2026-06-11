# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6_30.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6_30.h`
Purpose: v6.30 PCIe PCS offset definitions for newer/larger topologies.

Important symbols/configuration:
- Similar to v6.20 but with shifted offsets and explicit Gen4 EQ/FOM margining fields.

Dependencies/integration role:
- Used by large-lane x1e80100 Gen4x8 configuration.

Risks:
- Address shifts are substantial; reusing v6.20 tables here would be incorrect.

Study notes:
- Distinct layout likely reflects a larger or reorganized PCS block for wide-link PHYs.
