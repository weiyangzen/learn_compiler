# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v5.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v5.h`
- Purpose: compact V5-specific DP PHY offset header.
- Important symbols: `QSERDES_V5_DP_PHY_VCO_DIV`, `...AUX_INTERRUPT_STATUS`, `...STATUS`.
- Dependencies/integration: visible combo code uses V5-family DP tables but largely reuses V4 logic; this header provides the few offsets that changed.
- Risks: sparse header increases the chance that callers accidentally rely on V4 constants for unchanged registers without documenting that dependency.
- Study notes: this file shows that some hardware generations only need delta headers, not full register catalogs.
