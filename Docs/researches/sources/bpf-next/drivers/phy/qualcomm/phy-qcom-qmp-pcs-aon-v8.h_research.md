# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-aon-v8.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-aon-v8.h`
Purpose: register-offset header for QMP v8 PCS_AON block.

Important symbols/configuration:
- Defines clamp/toggle registers for USB3, USB4, DP, plus `DUMMY_STATUS`.

Dependencies/integration role:
- Supports newer v8 PHYs with multiple AON-controlled protocol domains.

Risks:
- Mixed-protocol naming implies reuse outside PCIe; using wrong domain register would be easy in multi-protocol drivers.

Study notes:
- Compare with v6 AON header: v8 expands from one clamp bit to a richer AON control surface.
