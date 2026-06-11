# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v2.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v2.h`
- Purpose: V2-specific DP PHY register offsets.
- Important symbols: AUX interrupt/BIST registers, `QSERDES_V2_DP_PHY_VCO_DIV`, lane-control registers, and `QSERDES_V2_DP_PHY_STATUS`.
- Dependencies/integration: intended for versioned DP PHY support; not referenced by the visible combo driver subset.
- Risks: mostly a passive constant catalog; the odd commented line `// /* Only for QMP V2 PHY - DP PHY registers */` suggests minor style debt.
- Study notes: offsets differ materially from later V3+ headers, which is why the drivers keep per-version register maps.
