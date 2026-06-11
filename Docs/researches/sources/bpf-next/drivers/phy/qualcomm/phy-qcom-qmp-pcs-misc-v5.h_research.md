# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v5.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v5.h`
Purpose: minimal v5 PCS_MISC offset definitions.

Important symbols/configuration:
- Only `QPHY_V5_PCS_MISC_CLAMP_ENABLE`.

Dependencies/integration role:
- Likely enough for callers that only need clamp control while protocol-specific tuning lives elsewhere.

Risks:
- Very sparse coverage; users must not assume this is a complete v5 PCS_MISC map.

Study notes:
- The 2025 copyright suggests recent header extraction/cleanup, not necessarily new silicon support by itself.
