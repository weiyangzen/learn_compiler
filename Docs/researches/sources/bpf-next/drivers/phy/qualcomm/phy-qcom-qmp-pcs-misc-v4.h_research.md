# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v4.h

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v4.h`
Purpose: v4 PCS_MISC offset definitions.

Important symbols/configuration:
- Adds Type-C-oriented controls/status plus `CLAMP_ENABLE` and placeholder status.

Dependencies/integration role:
- Shared PCS_MISC address vocabulary for v4-capable protocol drivers.

Risks:
- Presence of Type-C registers shows PCS_MISC is shared infrastructure, not PCIe-specific.

Study notes:
- Unlike v3, this header does not expose oscillator-detect macros; those moved to PCIe PCS-specific headers for some flows.
